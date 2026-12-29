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

### encounter design (combat encounter)
**Meaning:** Designing an individual fight: which enemies appear, how and when they spawn, the space and cover they fight in, and the triggers and escalation, so the encounter teaches, tests or surprises the player at the intended difficulty.
**Usage:** "The arena encounter is too flat; add a second wave that flanks from the balcony."
**Related:** level design, spawn point (player start), difficulty curve
**Plain:** Planning a single fight in a game: which enemies show up, where, when, and in what kind of space.
**Simple:** Like planning a surprise party: who hides where, when they jump out, and which door the guest enters.

### marching cubes (isosurface extraction)
**Meaning:** An algorithm that converts a 3D grid of density or distance values into a triangle mesh by examining each cube cell and using a lookup table to place triangles where the surface crosses the threshold, used for voxel terrain and metaballs.
**Usage:** "Run marching cubes per chunk after each dig so the terrain mesh updates."
**Related:** voxel terrain, Signed Distance Field (SDF), procedural mesh
**Plain:** A method that turns a 3D grid of solid-or-empty values into a smooth surface made of triangles, often used for diggable terrain.
**Simple:** Like wrapping cling film over a pile of building blocks to get one smooth shape.

### Poisson disk sampling (blue-noise scattering)
**Meaning:** Generating random points where no two are closer than a minimum distance, giving natural-looking even coverage without clumps or grid patterns; used to scatter trees, rocks and props, and for sampling kernels in rendering.
**Usage:** "Use Poisson disk sampling for the tree scatter; pure random leaves clumps and bald patches."
**Related:** procedural scattering, blue-noise sampling pattern (spatial dithering pattern), procedural content generation (PCG)
**Plain:** Placing things at random but making sure none are too close together, so they look natural and evenly spread.
**Simple:** Planting seedlings at random spots, but always at least an arm's length apart.

### procedural dungeon generation (rooms and corridors)
**Meaning:** Algorithmically building level layouts, typically by placing rooms, then connecting them with corridors using methods like binary space partitioning, graph or spanning-tree connections and templates, common in roguelikes for endless replayable maps.
**Usage:** "The generator uses BSP for rooms and a minimum spanning tree plus a few extra loops for corridors."
**Related:** procedural content generation (PCG), roguelike and roguelite (permadeath), binary space partitioning (BSP), world seed (seeded procedural generation)
**Plain:** Letting the computer design the map automatically, placing rooms and linking them with hallways, so each playthrough is different.
**Simple:** Like a maze puzzle book that draws a brand-new maze every time you turn the page.

### additive scene loading (scene stacking)
**Meaning:** Loading extra scenes or sublevels on top of the ones already loaded, rather than replacing them, so a game can keep a persistent core such as the player and UI while streaming in or unloading areas and transitions.
**Usage:** "Load the boss arena additively so the HUD and player scene stay alive."
**Related:** scene (level, map), level streaming, seamless level transition (seamless travel)
**Plain:** Adding a new part of the game world on top of what is already loaded, instead of throwing everything away and starting fresh.
**Simple:** Adding a new train carriage while the train keeps running, instead of switching to a whole new train.

### level scripting (scripted events, level logic)
**Meaning:** Logic attached to a specific level that drives its events, such as opening doors, spawning enemies or starting cutscenes, usually triggered by volumes, interactions or timers and authored in visual scripting or a level script.
**Usage:** "That ambush is pure level scripting; the trigger volume at the bridge spawns the second squad."
**Related:** trigger volume, visual scripting (node-based scripting), cutscene (cinematic, in-engine cinematic)
**Plain:** The rules built into one particular game level that make things happen, like a door opening or enemies appearing when you walk somewhere.
**Simple:** Like a haunted house ride: step on a certain spot and a skeleton jumps out.

### voxel terrain (voxel world, voxel chunks)
**Meaning:** A world made of volumetric grid cells that store material or density, divided into chunks that are generated, edited, meshed and streamed independently, which allows fully diggable or buildable terrain.
**Usage:** "Only remesh the chunk that changed; remeshing neighbours on every block edit kills the frame."
**Related:** marching cubes, chunking (asset chunks), world seed (seeded procedural generation)
**Plain:** A game world built from tiny 3D blocks, split into sections that can be loaded and changed separately, so players can dig and build anywhere.
**Simple:** A world built from LEGO bricks, packed in separate boxes so you only open the box you need.

### wave function collapse (WFC)
**Meaning:** A constraint-solving generation algorithm that fills a grid by repeatedly picking the most constrained cell, choosing one of its allowed tiles, and propagating adjacency rules to neighbours, producing output locally consistent with example patterns.
**Usage:** "WFC gives us town layouts that look hand-made, but we need a backtrack when it hits a contradiction."
**Related:** procedural content generation (PCG), constraint satisfaction, tilemap
**Plain:** A way for the computer to build maps from tiles by following rules about which pieces may sit next to each other.
**Simple:** Doing a jigsaw by always placing the piece with the fewest possible fits first.

### cellular automata cave generation
**Meaning:** Generating organic caves by filling a grid with random noise and then repeatedly applying neighbour rules, such as a cell becoming wall if most neighbours are walls, which smooths noise into connected cave shapes.
**Usage:** "Run five smoothing passes of the cellular automaton, then flood-fill to remove sealed-off pockets."
**Related:** procedural dungeon generation, noise, procedural content generation (PCG)
**Plain:** Making natural-looking caves by starting with random speckles and then repeatedly tidying each spot based on its neighbours.
**Simple:** Sprinkle salt randomly, then keep sweeping lone grains into nearby piles until blobs form.

### greedy meshing (voxel face merging)
**Meaning:** Combining neighbouring identical voxel faces into larger rectangles before building the mesh, after hidden faces have been removed. It cuts the number of triangles sharply on flat areas, but different textures or lighting per block limit the merging.
**Usage:** "The flat desert drops from two thousand faces to a dozen with greedy meshing."
**Related:** voxel terrain, triangle budget / vertex cost, MagicaVoxel, mesh combining
**Plain:** Joining many small squares of a block world into a few big ones, so there is less to draw.
**Simple:** Like covering a floor with one big rug instead of two hundred matching carpet tiles.

### random walk level generation (drunkard's walk)
**Meaning:** Carving a cave or map by letting a digger wander in random steps until enough floor is open. Everything is connected automatically, but the shape is hard to control without limits or several diggers.
**Usage:** "Use a random walk for the caves; every tile is reachable by construction."
**Related:** cellular automata cave generation, procedural dungeon generation, world seed, random walk
**Plain:** Making a cave by letting an invisible digger stumble around at random.
**Simple:** Like a mole with no plan: the tunnels are odd, but they all belong together.

### BSP dungeon (space partitioning generation)
**Meaning:** A dungeon method that keeps splitting a rectangle into smaller ones, places a room in each final part and links neighbours with corridors. Rooms never overlap, but the result can look too tidy.
**Usage:** "The BSP dungeon looks like an office building, so knock out a few walls afterwards."
**Related:** procedural dungeon generation, binary space partitioning, random walk level generation, wave function collapse
**Plain:** Making a dungeon by cutting a big area into smaller and smaller pieces and putting a room in each.
**Simple:** Like cutting a tray of brownies and pressing one raisin into every piece.

### maze generation (recursive backtracker)
**Meaning:** Algorithms that create mazes by carving passages between grid cells until all are connected. The recursive backtracker gives long winding corridors, and removing some dead ends afterwards makes the maze more fun to play in.
**Usage:** "Remove a third of the dead ends, or the maze is just walking back."
**Related:** random walk level generation, depth-first search, procedural dungeon generation, backtracking
**Plain:** Methods by which a computer draws a maze in which every spot can be reached.
**Simple:** Like tunnelling through snow: dig until you are stuck, go back a bit and dig another way.

### diamond-square (midpoint displacement)
**Meaning:** A classic algorithm for fractal terrain that repeatedly sets the middle points of a grid to the average of their neighbours plus a shrinking random amount. It is simple and fast but can leave visible creases, which is why noise functions are more common now.
**Usage:** "Those straight ridges are typical diamond-square artefacts; switch to layered noise."
**Related:** heightmap terrain, fractal brownian motion, hydraulic erosion, world seed
**Plain:** A simple recipe for making bumpy landscapes by adjusting the points in the middle again and again.
**Simple:** Like crumpling paper: first big folds, then smaller creases between them, then tiny wrinkles.

### grid shadowcasting (roguelike field of view, recursive shadowcasting)
**Meaning:** An algorithm that finds which grid cells are visible from a point by sweeping outward and tracking the shadows cast by walls. It visits few cells more than once, unlike casting a line to every cell.
**Usage:** "Swap the ray-per-tile check for shadowcasting; it's faster and the pillars look right."
**Related:** fog of war, line of sight, grid and hex movement, vision cone
**Plain:** A way of finding which squares on a map you can see and which lie hidden behind walls.
**Simple:** Like switching on a lamp in a room full of pillars and marking the floor that stays dark.

### lock-and-key generation (mission graph, gating graph)
**Meaning:** Procedural generation that first builds a graph of goals, locks and keys and then creates rooms to fit it. It guarantees that every key can be reached before its lock and gives random levels real structure.
**Usage:** "Generate the lock-and-key graph first; the rooms are just decoration on top of it."
**Related:** gating, procedural dungeon generation, metroidvania, softlock and hardlock
**Plain:** Planning which key opens which door first and only then building the random level around it.
**Simple:** Like organising a treasure hunt: write the chain of clues first, then hide the envelopes.
