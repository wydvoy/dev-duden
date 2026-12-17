### world partition (grid-based world streaming)
**Meaning:** Storing a large world as one map split into a grid of cells that load and unload automatically around the player, instead of hand-made sub-levels.
**Usage:** "With world partition the cells around the player stream in automatically; nobody hand-places load triggers anymore."
**Related:** level streaming, zone-based streaming, data layers, HLOD

### data layers
**Meaning:** Named groups of world content that can be loaded or switched on and off together at runtime or in the editor, such as a quest state, a season or a destroyed version of a town.
**Usage:** "Put the post-battle debris in its own data layer and turn it on when the siege quest ends."
**Related:** world partition, level instances, level streaming

### level instance (packed level)
**Meaning:** A reusable group of placed actors saved as its own small level and placed many times in the world, such as a house interior or a camp.
**Usage:** "Make the outpost a level instance; fixing it once fixes all twelve copies."
**Related:** prefab / actor blueprint, modular kit, data layers

### procedural content generation (PCG)
**Meaning:** Generating world content such as scatter, buildings, paths or whole levels from rules, graphs and inputs, rather than placing every item by hand.
**Usage:** "The PCG graph scatters rocks along the river bank and leaves a gap wherever the path spline runs."
**Related:** procedural scattering, biome rules, spline tools, road generation

### spline tools (spline meshes)
**Meaning:** Editor tools that place or deform meshes along a curve, used for roads, fences, pipes, rivers and cables.
**Usage:** "Draw the fence as a spline; the posts snap to the terrain and the rails bend with the curve."
**Related:** Spline, road generation, procedural content generation

### road generation
**Meaning:** Building roads from splines or networks, deforming the terrain under them, generating junctions and markings, and clearing nearby foliage and props.
**Usage:** "The road tool flattens the terrain under the spline, but the culverts still need to be placed by hand."
**Related:** spline tools, terrain sculpting, procedural content generation

### terrain sculpting (landscape sculpting)
**Meaning:** Shaping the terrain heightmap in the editor with brushes for raising, smoothing, flattening and erosion, often starting from generated or real-world height data.
**Usage:** "Sculpt the ridge by hand, then run erosion so the slopes get natural gullies."
**Related:** height map, hydraulic erosion, landscape layers

### landscape layers (terrain paint layers)
**Meaning:** The material layers painted onto a terrain, such as grass, dirt, rock or snow, each with a weight map; also separate non-destructive sculpt or paint layers that stack.
**Usage:** "The cliffs use the rock landscape layer by slope automatically; only the paths are painted by hand."
**Related:** terrain blending, runtime virtual texturing, biome rules
