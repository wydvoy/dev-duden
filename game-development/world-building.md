### world partition (grid-based world streaming)
**Meaning:** Storing a large world as one map split into a grid of cells that load and unload automatically around the player, instead of hand-made sub-levels.
**Usage:** "With world partition the cells around the player stream in automatically; nobody hand-places load triggers anymore."
**Related:** level streaming, zone-based streaming, data layers, HLOD
**Plain:** Storing a large game world as one map divided into grid squares that load and unload automatically around the player, instead of hand-made separate areas.
**Simple:** As you ride across an open world, the squares ahead quietly load in while the ones behind you are dropped.

### data layers
**Meaning:** Named groups of world content that can be loaded or switched on and off together at runtime or in the editor, such as a quest state, a season or a destroyed version of a town.
**Usage:** "Put the post-battle debris in its own data layer and turn it on when the siege quest ends."
**Related:** world partition, level instances, level streaming
**Plain:** Named groups of world content that can be turned on or off together, during play or editing, such as a quest stage, a season or a ruined town.
**Simple:** After the battle, a whole set of rubble, smoke and broken carts switches on at once across the town.

### level instance (packed level)
**Meaning:** A reusable group of placed actors saved as its own small level and placed many times in the world, such as a house interior or a camp.
**Usage:** "Make the outpost a level instance; fixing it once fixes all twelve copies."
**Related:** prefab / actor blueprint, modular kit, data layers
**Plain:** A reusable group of placed objects saved as its own small level and placed many times in the world, like a house interior or a camp.
**Simple:** A designer fixes a leaky roof in one outpost, and all twelve copies of that outpost across the map get fixed too.

### procedural content generation (PCG)
**Meaning:** Generating world content such as scatter, buildings, paths or whole levels from rules, graphs and inputs, rather than placing every item by hand.
**Usage:** "The PCG graph scatters rocks along the river bank and leaves a gap wherever the path spline runs."
**Related:** procedural scattering, biome rules, spline tools, road generation
**Plain:** Creating world content such as scattered objects, buildings, paths or whole levels from rules and inputs, rather than placing every item by hand.
**Simple:** A designer sets rules, 'rocks along rivers, none on paths', and the tool fills the whole riverbank automatically.

### spline tools (spline meshes)
**Meaning:** Editor tools that place or deform meshes along a curve, used for roads, fences, pipes, rivers and cables.
**Usage:** "Draw the fence as a spline; the posts snap to the terrain and the rails bend with the curve."
**Related:** Spline, road generation, procedural content generation
**Plain:** Editor tools that place or bend objects along a drawn curve, used for roads, fences, pipes, rivers and cables.
**Simple:** A designer draws a wiggly line across a hill, and a fence appears along it, posts upright and rails bending smoothly.

### road generation
**Meaning:** Building roads from splines or networks, deforming the terrain under them, generating junctions and markings, and clearing nearby foliage and props.
**Usage:** "The road tool flattens the terrain under the spline, but the culverts still need to be placed by hand."
**Related:** spline tools, terrain sculpting, procedural content generation
**Plain:** Building roads from curves or connected networks, reshaping the ground under them, creating junctions and markings, and clearing nearby plants and objects.
**Simple:** A designer drags a road across a forest. The ground flattens beneath it, trees nearby vanish, and lane lines appear.

### terrain sculpting (landscape sculpting)
**Meaning:** Shaping the terrain heightmap in the editor with brushes for raising, smoothing, flattening and erosion, often starting from generated or real-world height data.
**Usage:** "Sculpt the ridge by hand, then run erosion so the slopes get natural gullies."
**Related:** height map, hydraulic erosion, landscape layers
**Plain:** Shaping the ground's height in an editor with brushes that raise, smooth, flatten and wear it down, often starting from generated or real-world height data.
**Simple:** Like shaping sand with your hands: push up a ridge, smooth the sides, then let rain carve little gullies.

### landscape layers (terrain paint layers)
**Meaning:** The material layers painted onto a terrain, such as grass, dirt, rock or snow, each with a weight map; also separate non-destructive sculpt or paint layers that stack.
**Usage:** "The cliffs use the rock landscape layer by slope automatically; only the paths are painted by hand."
**Related:** terrain blending, runtime virtual texturing, biome rules
**Plain:** Materials painted onto terrain, like grass, dirt, rock or snow, each with its own amount map. The term also means separate stackable sculpt or paint layers you can undo.
**Simple:** A designer paints dirt where people walk and rock on steep cliffs, and grass fills everything else.

### blockout (greybox, whitebox)
**Meaning:** A rough version of a level built from simple untextured shapes to test layout, scale, sightlines, movement and pacing before art production. Changes are cheap at this stage, so designers iterate on gameplay here.
**Usage:** "Don't send it to environment art yet; the blockout still has a choke point nobody can get through."
**Related:** level design, set dressing, terrain sculpting (landscape sculpting)
**Plain:** A first draft of a game level made from plain grey boxes, so the team can test whether it plays well before artists make it look nice.
**Simple:** Using cardboard boxes to try out furniture positions in a room before buying the real furniture.

### heightmap terrain (heightfield)
**Meaning:** Terrain stored as a 2D grid of height values, often a grayscale image, turned into a mesh at runtime or in the editor. It is compact and easy to sculpt and stream, but cannot represent caves or overhangs.
**Usage:** "The heightmap terrain is 4k by 4k at one meter per sample; the cliffs are separate meshes."
**Related:** terrain sculpting (landscape sculpting), terrain blending, level of detail (LOD)
**Plain:** A way to build game landscapes from a black-and-white picture where brighter spots mean higher ground.
**Simple:** Like a topographic map where each square says how tall the ground is there, so you can rebuild the hills from it.

### level design
**Meaning:** The discipline of laying out a game's playable spaces, including routes, encounters, pacing, sightlines, cover and player guidance. Level designers work from blockout to final layout together with gameplay and art.
**Usage:** "Level design moved the checkpoint before the bridge so players don't redo the whole fight."
**Related:** blockout (greybox, whitebox), spawn point (player start), open world (open-world design)
**Plain:** Planning the places a player moves through in a game, where challenges appear and how the player knows where to go next.
**Simple:** Like designing a theme park: where the paths go, where rides sit, and where people naturally walk next.

### open world (open-world design)
**Meaning:** A game structure with a large, continuous environment players can explore freely and in a mostly non-linear order. It relies on world streaming, level of detail and systemic content to stay seamless and performant.
**Usage:** "Open world means we can't hide loading behind doors; everything has to stream in the background."
**Related:** level streaming, world partition (grid-based world streaming), level design
**Plain:** A game where you can roam a big world in any direction and choose what to do, without separate levels in a fixed order.
**Simple:** Exploring a whole city on foot as you like, instead of following a guided tour from stop to stop.

### world seed (seeded procedural generation)
**Meaning:** A number that initialises the random generator used for procedural content, so the same seed always produces the same world, dungeon or loot. Seeds make generated content reproducible for debugging and shareable between players.
**Usage:** "Paste the world seed into the bug report so we can regenerate the exact map where it crashed."
**Related:** procedural content generation (PCG), pseudo-random number generator (PRNG), seeds (random seeds, RNG state)
**Plain:** A starting number that a game uses to build a random world. Using the same number again rebuilds exactly the same world.
**Simple:** Like a recipe code: give a friend the same code and they bake exactly the same cake.

### spawn point (player start)
**Meaning:** A marked location and orientation in a level where players, enemies or items are created at start or respawn. Spawn logic often picks among several points using rules like distance from enemies or team.
**Usage:** "Move the spawn point back; players are respawning in the enemy's line of fire."
**Related:** entity spawning (spawn), level design, checkpoint
**Plain:** A spot in a game level where a player or character appears when the game starts or after they are defeated.
**Simple:** The starting square on a board game where your piece goes at the beginning or after being sent back.
