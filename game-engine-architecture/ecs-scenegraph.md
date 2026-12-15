### entity (ent)
**Meaning:** A unique identifier (usually an integer ID) that groups zero or more components; carries no behavior or data of its own.
**Usage:** "Spawn a new entity with ent = world.createEntity();"
**Related:** component, archetype, world, system

### component (comp)
**Meaning:** A plain data struct that adds a specific aspect (position, mesh, animation) to an entity; composed rather than inherited.
**Usage:** "Add a Transform comp via world.addComponent<Transform>(ent, pos, rot);"
**Related:** entity, archetype, system, pool

### archetype (archetype, archt)
**Meaning:** A grouping of component types that defines a dense layout; all entities of the same archetype share the same component layout for cache efficiency.
**Usage:** "Create an archetype of Position+Velocity+Mesh for all moving objects."
**Related:** component, entity, pool, system

### ECS world (world)
**Meaning:** The container that owns all entities, archetypes, and systems; mediates component access and system scheduling.
**Usage:** "The world processes all systems each frame via world.update(delta)."
**Related:** entity, component, archetype, system

### system (sys)
**Meaning:** Code that operates on component groups; reads/writes components via the world without owning entities directly.
**Usage:** "The position system queries world for all entities with Position and Velocity."
**Related:** entity, component, archetype, world, scheduler

### system scheduler (sched)
**Meaning:** Determines the order in which systems run each frame; respects archetype overlaps and read/write dependencies.
**Usage:** "The scheduler serializes the physics system before the collision system."
**Related:** system, archetype, dependency, job system

### component pool (pool)
**Meaning:** A contiguous memory block per component type; avoids pointer chasing and cache misses by keeping data dense.
**Usage:** "Each archetype holds a pool<Position> so the system can iterate linearly."
**Related:** component, archetype, memory layout, cache

### transform hierarchy (hierarchy)
**Meaning:** A parent-child transform graph where child local transforms are resolved against parent world transforms; often stored as a scene graph.
**Usage:** "Playback the skeleton hierarchy from root to leaf each animation frame."
**Related:** component, entity, world, matrix, bone

### object lifetime (lifetime)
**Meaning:** The model by which entities are created, marked for removal, and actually destroyed (e.g., deferred deletion, garbage collection).
**Usage:** "Mark the entity for removal; the world frees it after the current system pass."
**Related:** entity, world, garbage collection, deferred delete

### sparse set
**Meaning:** A component storage structure pairing a sparse index array with a dense value array, giving O(1) add/remove and iteration in insertion order.
**Usage:** "Use a sparse set when component order matters and adds/removes are frequent."
**Related:** component, dense-sparse, archetype, entity

### dense-sparse storage
**Meaning:** The split layout (sparse per-entity index into dense per-component data) that decouples entity identity from data layout for fast lookup and iteration.
**Usage:** "Dense-sparse storage keeps iteration tight even when most entities lack the component."
**Related:** sparse set, struct of arrays, component, archetype

### generational index (handle versioning)
**Meaning:** An entity/reference encoding that bumps a generation counter on reuse, so stale handles fail safely instead of aliasing new objects.
**Usage:** "A generational index turns a dangling reference into a clean assert instead of corruption."
**Related:** entity handle, object lifetime, deferred destruction, free list

### entity handle (typed handle)
**Meaning:** A lightweight reference to an entity or component that may carry a type tag, safe to store in other components without owning it.
**Usage:** "Store the target as an entity handle so the combat component survives entity recycling."
**Related:** generational index, entity, component, free list

### component type registry (type id)
**Meaning:** The table mapping component types to compact type IDs used in archetypes, queries and serialized data.
**Usage:** "The component type registry assigns a stable id to every registered component struct."
**Related:** archetype, component, serialization, ECS world

### struct of arrays (SoA)
**Meaning:** A layout storing each component field in its own contiguous array, maximizing cache line use when systems scan many entities.
**Usage:** "SoA layout lets the movement system stream positions without touching rotation bytes."
**Related:** array of structures, dense-sparse, chunked storage, data-oriented design

### array of structures (AoS)
**Meaning:** A layout storing each entity's components together in one record, convenient for few-component access but wasteful for bulk scans.
**Usage:** "AoS is fine for the UI list; switch the hot paths to SoA."
**Related:** struct of arrays, component, chunked storage

### chunked storage (chunks)
**Meaning:** Component data split into fixed-size blocks (chunks) so large datasets stream, resize and parallelize without one huge allocation.
**Usage:** "Chunked storage lets the job system split component iteration across workers."
**Related:** struct of arrays, archetype, parallel-for, memory pool

### archetype switching (migration)
**Meaning:** Moving an entity between archetypes when components are added or removed, copying its data into the new dense layout.
**Usage:** "Archetype switching on addComponent keeps the Position+Velocity query dense."
**Related:** archetype, component, ECS world, memory copy

### archetype hopping
**Meaning:** The cost of following cross-archetype links during a query when matching entities are spread over several archetypes.
**Usage:** "Merge the two similar archetypes to reduce archetype hopping in the render query."
**Related:** archetype, systems scheduling, cache locality

### prefab
**Meaning:** A reusable entity template (a saved set of components and hierarchy) instantiated many times with per-instance overrides.
**Usage:** "Author the enemy prefab once, then place fifty instances in the level."
**Related:** entity template, scene graph, asset pipeline, component factory

### entity template
**Meaning:** A blueprint describing default components for spawned entities, often resolved from asset data at instantiation.
**Usage:** "The spawner reads the entity template and fills in randomized components."
**Related:** prefab, component factory, ECS world

### component factory
**Meaning:** The code that constructs default or data-driven components when an entity is created, often driven by templates or scripts.
**Usage:** "The component factory fills default health and mesh values from the template."
**Related:** entity template, prefab, ECS world, scripting

### read-write sets (system dependency declaration)
**Meaning:** Declaring which components each system reads and writes so the scheduler can order and parallelize systems without manual sequencing.
**Usage:** "Declare write access to Transform so the scheduler runs us before the cull system."
**Related:** system scheduling, archetype, task graph, systems scheduling

### system ordering constraints
**Meaning:** Rules that force certain systems to run before or after others (physics before particles, animation before skinning).
**Usage:** "The ordering constraint keeps the animation system ahead of the render gather."
**Related:** system scheduler, read-write sets, task graph

### parallel system groups
**Meaning:** Systems with no data conflicts grouped to run concurrently on worker threads within one frame.
**Usage:** "The parallel system groups run lighting, audio and particles at the same time."
**Related:** task graph, job system, read-write sets, systems scheduling

### reactive systems (event-driven triggers)
**Meaning:** Systems that run only when their matching data or events change, rather than every frame, saving work on static content.
**Usage:** "Reactive systems wake the audio listener only when the camera entity changes."
**Related:** event bus, system scheduler, ECS world, dirty flag

### scene graph
**Meaning:** A tree of nodes organizing scene objects by hierarchy and transform, supporting traversal, culling and inheritance of state.
**Usage:** "The scene graph drives frustum culling by walking parents before children."
**Related:** scene graph node, transform hierarchy, ECS world, spatial culling

### scene graph node (scene node)
**Meaning:** One element of the scene tree, holding a local transform plus children and optional renderable/audio components.
**Usage:** "Each scene graph node caches its world matrix for the renderer."
**Related:** scene graph, local-to-world transform, transform propagation, socket

### scene graph traversal
**Meaning:** Visiting nodes in order (typically depth-first) to update transforms, cull, or gather draw lists each frame.
**Usage:** "Scene graph traversal recomputes world matrices before the render pass builds its list."
**Related:** scene graph, local-to-world transform, frustum culling, dirty flag

### local-to-world transform
**Meaning:** The matrix composition that converts an object's local space into world space by multiplying parent transforms down the hierarchy.
**Usage:** "Compute the local-to-world transform once per node and cache it for all children."
**Related:** scene graph node, transform propagation, transform hierarchy, dirty flag

### transform propagation
**Meaning:** Updating descendant world transforms when a parent moves, usually cascading only through subtrees marked dirty.
**Usage:** "Transform propagation stops at nodes whose cached matrices are still clean."
**Related:** dirty flag, local-to-world transform, scene graph traversal

### dirty flag
**Meaning:** A boolean marking data as stale so dependent recomputation (world matrices, bounds, draw lists) happens lazily only when needed.
**Usage:** "Setting the dirty flag on move defers matrix rebuild until the renderer asks."
**Related:** transform propagation, scene graph, lazy evaluation, ECS world

### spatial culling
**Meaning:** Reducing work by selecting only objects near the camera or inside the view volume using spatial structures like trees or grids.
**Usage:** "Spatial culling keeps the draw call count flat as the world grows."
**Related:** bounding volume, quadtree, octree, scene graph traversal

### bounding volume (BV)
**Meaning:** A simple enclosing shape (sphere, AABB, OBB) used for fast overlap and culling tests before detailed checks.
**Usage:** "Test the bounding volume first; only overlapping objects get the exact mesh test."
**Related:** spatial culling, quadtree, AABB, scene graph

### quadtree
**Meaning:** A 2D recursive subdivision of space into quadrants, used for spatial queries, culling and streaming of planar worlds.
**Usage:** "The quadtree indexes map tiles so only visible cells stream in."
**Related:** octree, spatial hashing, spatial culling, bounding volume

### octree
**Meaning:** A 3D recursive subdivision into eight octants, the standard spatial index for 3D culling, collision broad-phase and LOD.
**Usage:** "Build an octree over the level so physics queries touch only nearby leaves."
**Related:** quadtree, spatial culling, level of detail, spatial hashing

### spatial hashing
**Meaning:** Bucketing objects into hash-grid cells for O(1) neighbor lookup, ideal for uniformly distributed dynamic objects.
**Usage:** "Spatial hashing answers 'what's near this point' without tree traversal."
**Related:** quadtree, octree, broad phase, spatial culling

### binary space partitioning (BSP)
**Meaning:** Recursively splitting space with planes into cells, classically used for indoor level structure, portals and render ordering.
**Usage:** "The BSP tree orders interior rooms for the portal renderer."
**Related:** portal rendering, scene graph, spatial culling, quadtree

### zone-based streaming (cells, zones)
**Meaning:** Dividing a world into named zones or cells loaded and unloaded as the player moves between them.
**Usage:** "Zone-based streaming swaps interior cells as the player walks the station."
**Related:** level streaming, quadtree, asset pipeline, scene graph

### level streaming
**Meaning:** Loading level parts asynchronously as the player approaches and unloading them behind, keeping memory bounded in large worlds.
**Usage:** "Level streaming prefetches the next district while the current one is visible."
**Related:** zone-based streaming, asset pipeline, streaming memory, spatial culling

### persistent entity
**Meaning:** An entity that survives level or scene transitions (player, settings, inventory), stored outside the streamed scene.
**Usage:** "Keep the player a persistent entity so inventory carries across streaming loads."
**Related:** transient entity, ECS world, scene graph, object lifetime

### transient entity
**Meaning:** An entity scoped to a level or scene lifetime, destroyed automatically when that scene unloads.
**Usage:** "Mark foliage transient so unloading the zone frees it without bookkeeping."
**Related:** persistent entity, object lifetime, zone-based streaming, deferred destruction

### object pooling (entity reuse)
**Meaning:** Recycling entity/component memory instead of freeing and reallocating, avoiding allocator churn and handle invalidation for frequent spawn/destroy.
**Usage:** "Object pooling reuses bullet entities instead of hammering the allocator."
**Related:** free list, generational index, memory pool, deferred destruction

### deferred destruction (destroy queue)
**Meaning:** Collecting destroy requests during a frame and actually freeing entities at a safe point, so systems can keep valid references mid-pass.
**Usage:** "The deferred destruction queue frees marked entities after all systems finish."
**Related:** object lifetime, generational index, ECS world, deferred commands

### entity-parent link
**Meaning:** The stored parent-child relationship in the entity/scene data that defines transform and lifecycle inheritance.
**Usage:** "The entity-parent link lets attaching a weapon to a hand inherit its motion."
**Related:** transform hierarchy, scene graph node, socket, persistent entity

### socket (attach point)
**Meaning:** A named transform point on a skeleton or mesh used to attach other objects (weapons, effects) that follow animation.
**Usage:** "Attach the muzzle flash to the weapon socket so it tracks the barrel bone."
**Related:** skeletal hierarchy, entity-parent link, transform hierarchy, scene graph

### skeletal hierarchy
**Meaning:** The joint tree of a skinned mesh whose transforms drive vertex deformation each animation frame.
**Usage:** "Update the skeletal hierarchy before skinning so poses render correctly."
**Related:** socket, transform hierarchy, animation, scene graph node

### composition over inheritance
**Meaning:** The ECS principle of building behavior from composed components rather than class hierarchies, avoiding deep inheritance trees.
**Usage:** "Composition over inheritance means adding flight is one more component, not a subclass."
**Related:** component, entity, prefab, hybrid ECS

### hybrid ECS
**Meaning:** An architecture mixing ECS components with optional inheritance or OOP objects where the data-oriented benefits matter less.
**Usage:** "A hybrid ECS keeps UI widgets OOP but gameplay entities pure ECS."
**Related:** ECS world, component, composition over inheritance, scene graph

### data-oriented design (DOD)
**Meaning:** Structuring data as contiguous, cache-friendly arrays processed by systems, optimizing for memory bandwidth over object elegance.
**Usage:** "Data-oriented design put all transforms in one array and halved our update time."
**Related:** struct of arrays, chunked storage, archetype, cache locality

### component query (query)
**Meaning:** A request for all entities possessing a given set of components, the basic way systems find their working set.
**Usage:** "Query the world for entities with Health and AIState to run combat logic."
**Related:** view, archetype, ECS world, system

### view
**Meaning:** An iterable projection of query results giving typed access to each matched entity's components during iteration.
**Usage:** "The view yields entity plus Position and Velocity refs for each match."
**Related:** component query, archetype, system, chunked storage

### tag component (marker component)
**Meaning:** A zero-data component whose presence alone marks entities for queries, e.g., "isEnemy" or "needsUpdate".
**Usage:** "Add a tag component so the cleanup system only touches stale entities."
**Related:** component, component query, ECS world, prefab

### singleton component
**Meaning:** A component that exists exactly once per world, holding global state like game time, score or the spawn table.
**Usage:** "Store the match clock in a singleton component every system can read."
**Related:** ECS world, component, persistent entity, frame state

### entity spawning (spawn)
**Meaning:** The API for creating entities with initial components, often from templates, scripts or level data.
**Usage:** "Spawn the pickup from the template with a randomized rotation."
**Related:** entity template, prefab, ECS world, component factory

### scene instantiation
**Meaning:** Building runtime entities from serialized scene or prefab data, resolving references and applying overrides.
**Usage:** "Scene instantiation loads the level file and wires up all entity links."
**Related:** prefab, entity spawning, scene serialization format, GUID

### world partitioning (subworlds)
**Meaning:** Splitting a world into independently updated or simulated regions so distant areas cost less per frame.
**Usage:** "World partitioning simulates the streamed district at full rate and the rest at low rate."
**Related:** zone-based streaming, ECS world, level streaming, LOD component

### LOD component
**Meaning:** A component selecting an object's detail level from distance, screen size or importance, driving mesh and animation swaps.
**Usage:** "The LOD component drops distant buildings to impostor meshes."
**Related:** octree, level of detail, component, spatial culling

### frame interpolation (interpolation)
**Meaning:** Smoothing rendered transforms between fixed simulation steps so motion stays fluid at any render rate.
**Usage:** "Frame interpolation blends between the last two physics poses for render."
**Related:** fixed timestep, simulation clock, render clock, transform hierarchy

### data ownership (write authority)
**Meaning:** The rule that exactly one system writes each component, keeping parallel systems free of data races.
**Usage:** "Data ownership gives the movement system sole write access to Transform."
**Related:** read-write sets, system scheduler, thread safety contract, archetype