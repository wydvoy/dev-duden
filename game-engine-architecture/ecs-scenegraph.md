### entity (ent)
**Meaning:** A unique identifier (usually an integer ID) that groups zero or more components; carries no behavior or data of its own.
**Usage:** "Spawn a new entity with ent = world.createEntity();"
**Related:** component, archetype, world, system
**Plain:** An entity is just a unique ID number that ties together some data pieces called components. It holds no data or behavior of its own.
**Simple:** A coat-check ticket numbered 42 holds nothing itself, but it connects to your coat, scarf and umbrella.

### component (comp)
**Meaning:** A plain data struct that adds a specific aspect (position, mesh, animation) to an entity; composed rather than inherited.
**Usage:** "Add a Transform comp via world.addComponent<Transform>(ent, pos, rot);"
**Related:** entity, archetype, system, pool
**Plain:** A component is a plain bundle of data that gives an entity one trait, like position, shape or animation. Entities get their abilities by combining components, not by inheriting from a family tree.
**Simple:** A toy figure gets a hat, then a sword, then wheels. Each snap-on part adds one trait, and any figure can wear any part.

### archetype (archetype, archt)
**Meaning:** A grouping of component types that defines a dense layout; all entities of the same archetype share the same component layout for cache efficiency.
**Usage:** "Create an archetype of Position+Velocity+Mesh for all moving objects."
**Related:** component, entity, pool, system
**Plain:** An archetype is one exact combination of component types. All entities with that same combination are stored together in the same tightly packed layout, which makes them faster to process.
**Simple:** All the cars in a parking garage are grouped together on one floor, so the washer moves down a single row without detours.

### ECS world (world)
**Meaning:** The container that owns all entities, archetypes, and systems; mediates component access and system scheduling.
**Usage:** "The world processes all systems each frame via world.update(delta)."
**Related:** entity, component, archetype, system
**Plain:** The world is the container that owns every entity, its component groupings and the systems. It controls how data is accessed and when each system runs.
**Simple:** A game board holds all the pieces and the rulebook. Every move goes through the board, which decides whose turn comes next.

### system (sys)
**Meaning:** Code that operates on component groups; reads/writes components via the world without owning entities directly.
**Usage:** "The position system queries world for all entities with Position and Velocity."
**Related:** entity, component, archetype, scheduler
**Plain:** A system is code that works on every entity having a certain set of components. It reads and changes their data through the world, without owning the entities.
**Simple:** A sprinkler waters every plant tagged "needs water" each morning, whichever garden bed it sits in.

### system scheduler (sched)
**Meaning:** Determines the order in which systems run each frame; respects archetype overlaps and read/write dependencies.
**Usage:** "The scheduler serializes the physics system before the collision system."
**Related:** system, archetype, dependency, job system
**Plain:** The scheduler decides the order systems run each frame. It considers which systems read or change the same data, so they don't interfere.
**Simple:** Painters wait until plasterers finish a wall, but the electricians in another room can work at the same time.

### component pool (pool)
**Meaning:** A contiguous memory block per component type; avoids pointer chasing and cache misses by keeping data dense.
**Usage:** "Each archetype holds a pool<Position> so the system can iterate linearly."
**Related:** component, archetype, memory layout, cache
**Plain:** Each component type gets its own continuous block of memory, with all values packed side by side. The computer reads them in one smooth pass instead of jumping around.
**Simple:** All the eggs sit in one carton in a row. You grab them one after another, instead of hunting through the whole fridge.

### transform hierarchy (hierarchy)
**Meaning:** A parent-child transform graph where child local transforms are resolved against parent world transforms; often stored as a scene graph.
**Usage:** "Playback the skeleton hierarchy from root to leaf each animation frame."
**Related:** component, entity, world, matrix
**Plain:** Objects are linked as parents and children. A child's position and rotation are set relative to its parent, so moving the parent carries the children along.
**Simple:** A character waves an arm, and the hand and the sword it holds swing along automatically.

### object lifetime (lifetime)
**Meaning:** The model by which entities are created, marked for removal, and actually destroyed (e.g., deferred deletion, garbage collection).
**Usage:** "Mark the entity for removal; the world frees it after the current system pass."
**Related:** entity, world, garbage collection, deferred delete
**Plain:** This describes how entities are created, marked for removal and actually destroyed. Removal is often delayed until a safe moment, rather than happening instantly.
**Simple:** A defeated enemy gets a "remove" sticker. It vanishes only after everyone finishes their turn, so no one grabs it halfway.

### sparse set
**Meaning:** A component storage structure pairing a sparse index array with a dense value array, giving O(1) add/remove and iteration in insertion order.
**Usage:** "Use a sparse set when component order matters and adds/removes are frequent."
**Related:** component, dense-sparse, archetype, entity
**Plain:** A storage method pairs a large lookup list indexed by entity with a packed list of the actual values. Adding, removing and finding take the same quick time, and the packed list is easy to scan.
**Simple:** A hotel's front desk book says guest 512 is in room 3. The rooms are numbered without gaps, so cleaners sweep straight down the hall.

### dense-sparse storage
**Meaning:** The split layout (sparse per-entity index into dense per-component data) that decouples entity identity from data layout for fast lookup and iteration.
**Usage:** "Dense-sparse storage keeps iteration tight even when most entities lack the component."
**Related:** sparse set, struct of arrays, component, archetype
**Plain:** Each entity's ID points into a packed list of component data, so where the data sits doesn't depend on the ID. Finding one entity and scanning all of them both stay fast.
**Simple:** Club members have scattered ID numbers, but the club's lockers sit in one tidy row. A chart matches each ID to a locker.

### generational index (handle versioning)
**Meaning:** An entity/reference encoding that bumps a generation counter on reuse, so stale handles fail safely instead of aliasing new objects.
**Usage:** "A generational index turns a dangling reference into a clean assert instead of corruption."
**Related:** entity handle, object lifetime, deferred destruction, free list
**Plain:** When a slot is reused for a new object, a counter on it goes up. Old references still carry the old count, so they fail safely instead of pointing at the new object.
**Simple:** An apartment's new tenant changes the lock. The old tenant's key no longer fits, so they can't walk in on the new person.

### entity handle (typed handle)
**Meaning:** A lightweight reference to an entity or component that may carry a type tag, safe to store in other components without owning it.
**Usage:** "Store the target as an entity handle so the combat component survives entity recycling."
**Related:** generational index, entity, component, free list
**Plain:** A handle is a lightweight reference to an entity or component, sometimes labeled with its type. It can be stored in other components without making them owners of it.
**Simple:** A guard's notebook says "watch player 7." The guard doesn't own player 7, only remembers who to follow.

### component type registry (type id)
**Meaning:** The table mapping component types to compact type IDs used in archetypes, queries and serialized data.
**Usage:** "The component type registry assigns a stable id to every registered component struct."
**Related:** archetype, component, serialization, ECS world
**Plain:** A table gives each component type a short ID number. Those numbers are used to describe groupings, search for entities and save data.
**Simple:** A library labels each kind of book with a short code like "FIC" or "BIO," so shelves, searches and records use the code.

### struct of arrays (SoA)
**Meaning:** A layout storing each component field in its own contiguous array, maximizing cache line use when systems scan many entities.
**Usage:** "SoA layout lets the movement system stream positions without touching rotation bytes."
**Related:** array of structures, dense-sparse, chunked storage, data-oriented design
**Plain:** Each field of a component is stored in its own continuous list, like all positions together and all rotations together. Code that scans one field across many entities reads memory efficiently.
**Simple:** A teacher keeps one sheet of every student's height and a separate sheet of ages. Measuring heights means reading just one sheet.

### array of structures (AoS)
**Meaning:** A layout storing each entity's components together in one record, convenient for few-component access but wasteful for bulk scans.
**Usage:** "AoS is fine for the UI list; switch the hot paths to SoA."
**Related:** struct of arrays, component, chunked storage
**Plain:** All of one entity's data is stored together in a single record, one after another. It's handy for looking at one entity, but wasteful when scanning one field across many.
**Simple:** Each student has a full profile card. To list everyone's height, you flip through every card, reading past names and birthdays.

### chunked storage (chunks)
**Meaning:** Component data split into fixed-size blocks (chunks) so large datasets stream, resize and parallelize without one huge allocation.
**Usage:** "Chunked storage lets the job system split component iteration across workers."
**Related:** struct of arrays, archetype, parallel-for, memory pool
**Plain:** Component data is split into fixed-size blocks instead of one giant block. Large amounts of data can then be loaded gradually, grown easily and handed to several workers in parallel.
**Simple:** A huge stack of letters is split into bundles of a hundred, and several helpers each grab a bundle to sort.

### archetype switching (migration)
**Meaning:** Moving an entity between archetypes when components are added or removed, copying its data into the new dense layout.
**Usage:** "Archetype switching on addComponent keeps the Position+Velocity query dense."
**Related:** archetype, component, ECS world, memory copy
**Plain:** When a component is added to or removed from an entity, the entity moves to the group for its new set of components. Its data is copied into that group's packed layout.
**Simple:** A student joins the choir, so they change classrooms and carry their books along to sit with the other singers.

### archetype hopping
**Meaning:** The extra cost when a query has to move between many archetypes because the matching entities are spread over them. Each jump leaves one tightly packed block of data and starts another, which weakens cache use.
**Usage:** "Merge the two similar archetypes to reduce archetype hopping in the render query."
**Related:** archetype, archetype fragmentation, archetype switching, cache locality
**Plain:** When a game looks for all objects with certain parts, those objects may be stored in several separate groups. Jumping from one group to the next during that search costs extra time.
**Simple:** You need every red sock, but they sit in five different drawers. Opening each drawer slows you down.

### prefab
**Meaning:** A reusable entity template (a saved set of components and hierarchy) instantiated many times with per-instance overrides.
**Usage:** "Author the enemy prefab once, then place fifty instances in the level."
**Related:** entity template, scene graph, asset pipeline, component factory
**Plain:** A prefab is a saved game object (its parts and sub-objects) that you reuse many times. Each copy can change a few settings without changing the original.
**Simple:** You design one goblin, then drop fifty goblins into a level. One goblin wears a red hat; the rest stay the same.

### entity template
**Meaning:** A blueprint describing default components for spawned entities, often resolved from asset data at instantiation.
**Usage:** "The spawner reads the entity template and fills in randomized components."
**Related:** prefab, component factory, ECS world
**Plain:** An entity template is a blueprint listing the default parts a new game object gets. The game reads it, often from saved files, whenever it creates that object.
**Simple:** A cookie cutter shapes every gingerbread man the same way. Each new cookie starts with the same outline before you decorate it.

### component factory
**Meaning:** The code that constructs default or data-driven components when an entity is created, often driven by templates or scripts.
**Usage:** "The component factory fills default health and mesh values from the template."
**Related:** entity template, prefab, ECS world, scripting
**Plain:** A component factory is the code that builds a new object's parts when the object is created. It fills in default values, often taken from a template or script.
**Simple:** A sandwich shop reads your order card and builds the sandwich: bread, cheese, lettuce, exactly as listed.

### read-write sets (system dependency declaration)
**Meaning:** Declaring which components each system reads and writes so the scheduler can order and parallelize systems without manual sequencing.
**Usage:** "Declare write access to Transform so the scheduler runs us before the cull system."
**Related:** system scheduling, archetype, task graph, systems scheduling
**Plain:** Each game routine states which kinds of data it only reads and which it changes. A scheduler (the part that decides run order) then orders routines and runs safe ones together automatically.
**Simple:** You tell the kitchen manager what you touch. Cooks who only read the menu work together; the one changing the soup goes first.

### system ordering constraints
**Meaning:** Rules that force certain systems to run before or after others (physics before particles, animation before skinning).
**Usage:** "The ordering constraint keeps the animation system ahead of the render gather."
**Related:** system scheduler, read-write sets, task graph
**Plain:** Ordering rules say that some game routines must run before or after others. For example, physics runs before particles, so particles use the updated positions.
**Simple:** You must put on socks before shoes. Swap the order and the shoes go on wrong.

### parallel system groups
**Meaning:** Systems with no data conflicts grouped to run concurrently on worker threads within one frame.
**Usage:** "The parallel system groups run lighting, audio and particles at the same time."
**Related:** task graph, job system, read-write sets, systems scheduling
**Plain:** Game routines that never touch the same data are grouped together. Within one frame (one redraw of the screen), the group runs at the same time on several processor cores.
**Simple:** Three friends clean different rooms at once instead of one person doing every room in turn.

### reactive systems (event-driven triggers)
**Meaning:** Systems that run only when their matching data or events change, rather than every frame, saving work on static content.
**Usage:** "Reactive systems wake the audio listener only when the camera entity changes."
**Related:** event bus, system scheduler, ECS world, dirty flag
**Plain:** Reactive routines run only when the data or events they watch change, instead of every frame. Nothing gets recomputed for parts of the game that stay still.
**Simple:** A doorbell rings only when someone presses it. Nobody checks the front door every minute.

### scene graph
**Meaning:** A tree of nodes organizing scene objects by hierarchy and transform, supporting traversal, culling and inheritance of state.
**Usage:** "The scene graph drives frustum culling by walking parents before children."
**Related:** scene graph node, transform hierarchy, ECS world, spatial culling
**Plain:** A scene graph is a tree that arranges everything in a game scene by parent and child. Children inherit position and settings from parents, and the game walks the tree to update or skip objects.
**Simple:** A table holds a plate, the plate holds an apple. Slide the table and the plate and apple slide with it.

### scene graph node (scene node)
**Meaning:** One element of the scene tree, holding a local transform plus children and optional renderable/audio components.
**Usage:** "Each scene graph node caches its world matrix for the renderer."
**Related:** scene graph, local-to-world transform, transform propagation, socket
**Plain:** A scene node is one item in the scene tree. It stores its own position relative to its parent, a list of children, and optionally something to draw or play as sound.
**Simple:** In a family tree, one person's box lists their children and where they live compared with their parents.

### scene graph traversal
**Meaning:** Visiting nodes in order (typically depth-first) to update transforms, cull, or gather draw lists each frame.
**Usage:** "Scene graph traversal recomputes world matrices before the render pass builds its list."
**Related:** scene graph, local-to-world transform, frustum culling, dirty flag
**Plain:** Each frame, the game visits every item in the scene tree in a set order, usually going deep into one branch before the next. Along the way it updates positions, skips hidden items or collects things to draw.
**Simple:** You check a folder, then every folder inside it, before moving to the next folder on the desk.

### local-to-world transform
**Meaning:** The matrix composition that converts an object's local space into world space by multiplying parent transforms down the hierarchy.
**Usage:** "Compute the local-to-world transform once per node and cache it for all children."
**Related:** scene graph node, transform propagation, transform hierarchy, dirty flag
**Plain:** An object stores its position relative to its parent. To find where it really sits in the world, the game combines its own position with each parent's, from the top of the tree down.
**Simple:** A cup sits on a tray carried by a waiter on a moving train. Its real spot combines all three movements.

### transform propagation
**Meaning:** Updating descendant world transforms when a parent moves, usually cascading only through subtrees marked dirty.
**Usage:** "Transform propagation stops at nodes whose cached matrices are still clean."
**Related:** dirty flag, local-to-world transform, scene graph traversal
**Plain:** When a parent object moves, the world positions of everything attached under it must be updated. Usually only branches marked as changed get recalculated.
**Simple:** Move a shelf and every book on it moves too. Books on other shelves stay put.

### dirty flag
**Meaning:** A boolean marking data as stale so dependent recomputation (world matrices, bounds, draw lists) happens lazily only when needed.
**Usage:** "Setting the dirty flag on move defers matrix rebuild until the renderer asks."
**Related:** transform propagation, scene graph, lazy evaluation, ECS world
**Plain:** A dirty flag is a yes/no marker saying some saved result is out of date. The program recalculates it only when something actually needs it.
**Simple:** You put a sticky note on a recipe: 'prices changed.' You redo the total only when someone asks for it.

### spatial culling
**Meaning:** Reducing work by selecting only objects near the camera or inside the view volume using spatial structures like trees or grids.
**Usage:** "Spatial culling keeps the draw call count flat as the world grows."
**Related:** bounding volume, quadtree, octree, scene graph traversal
**Plain:** Spatial culling skips work on objects far from the camera or outside its view. Map-like structures such as trees or grids help find the nearby objects quickly.
**Simple:** A theater only lights the stage the audience can see. The empty backstage stays dark.

### bounding volume (BV)
**Meaning:** A simple enclosing shape (sphere, AABB, OBB) used for fast overlap and culling tests before detailed checks.
**Usage:** "Test the bounding volume first; only overlapping objects get the exact mesh test."
**Related:** spatial culling, quadtree, AABB, scene graph
**Plain:** A bounding volume is a simple shape, like a sphere or box, wrapped around a detailed object. The game checks this cheap shape first, and only does exact checks if the shapes touch.
**Simple:** Before checking whether two sofas fit together, you see if their boxes even touch. If not, they clearly don't.

### quadtree
**Meaning:** A 2D recursive subdivision of space into quadrants, used for spatial queries, culling and streaming of planar worlds.
**Usage:** "The quadtree indexes map tiles so only visible cells stream in."
**Related:** octree, spatial hashing, spatial culling, bounding volume
**Plain:** A quadtree splits a flat area into four squares, then splits busy squares into four again, and so on. Finding what is near a point only searches a few small squares.
**Simple:** You find a shop by splitting a city map into four quarters, then splitting the crowded downtown quarter again, searching only the small piece near you.

### octree
**Meaning:** A 3D recursive subdivision into eight octants, the standard spatial index for 3D culling, collision broad-phase and LOD.
**Usage:** "Build an octree over the level so physics queries touch only nearby leaves."
**Related:** quadtree, spatial culling, level of detail, spatial hashing
**Plain:** An octree splits 3D space into eight boxes, then splits crowded boxes into eight again. Searches for collisions, visibility or detail level only look in nearby boxes.
**Simple:** A big storage cube has eight smaller cubes inside, each holding more cubes. You open only the cube near your toy.

### spatial hashing
**Meaning:** Bucketing objects into hash-grid cells for O(1) neighbor lookup, ideal for uniformly distributed dynamic objects.
**Usage:** "Spatial hashing answers 'what's near this point' without tree traversal."
**Related:** quadtree, octree, broad phase, spatial culling
**Plain:** Spatial hashing drops objects into the cells of an invisible grid. To find neighbors, you look only in the matching cell and its surrounding cells, taking about the same time however many objects exist.
**Simple:** A schoolyard is chalked into squares. To find kids near you, just look in your square and the ones touching it.

### binary space partitioning (BSP)
**Meaning:** Recursively splitting space with planes into cells, classically used for indoor level structure, portals and render ordering.
**Usage:** "The BSP tree orders interior rooms for the portal renderer."
**Related:** portal rendering, scene graph, spatial culling, quadtree
**Plain:** Binary space partitioning cuts space in two with a flat plane, then cuts each half again, and so on. It was classically used to organize indoor levels and decide drawing order.
**Simple:** You split a house with a wall, then split each side again, until every room is its own labeled space.

### zone-based streaming (cells, zones)
**Meaning:** Dividing a world into named zones or cells loaded and unloaded as the player moves between them.
**Usage:** "Zone-based streaming swaps interior cells as the player walks the station."
**Related:** level streaming, quadtree, asset pipeline, scene graph
**Plain:** The game world is divided into named zones or cells. As the player moves from one to another, nearby zones load and ones left behind unload.
**Simple:** Walking through a museum, lights turn on in the room you enter and off in the room you left.

### level streaming
**Meaning:** Loading level parts asynchronously as the player approaches and unloading them behind, keeping memory bounded in large worlds.
**Usage:** "Level streaming prefetches the next district while the current one is visible."
**Related:** zone-based streaming, asset pipeline, streaming memory, spatial culling
**Plain:** Parts of a level load in the background as the player approaches and unload once left behind. Memory use stays limited even in a huge world.
**Simple:** A train lays new track just ahead of itself and picks up the track behind it.

### persistent entity
**Meaning:** An entity that survives level or scene transitions (player, settings, inventory), stored outside the streamed scene.
**Usage:** "Keep the player a persistent entity so inventory carries across streaming loads."
**Related:** transient entity, ECS world, scene graph, object lifetime
**Plain:** A persistent entity is a game object, like the player or inventory, that survives when one level or scene is swapped for another. It is stored outside the scene being loaded.
**Simple:** You move to a new house, but your backpack comes with you.

### transient entity
**Meaning:** An entity scoped to a level or scene lifetime, destroyed automatically when that scene unloads.
**Usage:** "Mark foliage transient so unloading the zone frees it without bookkeeping."
**Related:** persistent entity, object lifetime, zone-based streaming, deferred destruction
**Plain:** A transient entity belongs to one level or scene. When that scene unloads, the object is destroyed automatically.
**Simple:** Sandcastles built on the beach wash away when the tide comes in. Nobody has to knock them down.

### object pooling (entity reuse)
**Meaning:** Recycling entity/component memory instead of freeing and reallocating, avoiding allocator churn and handle invalidation for frequent spawn/destroy.
**Usage:** "Object pooling reuses bullet entities instead of hammering the allocator."
**Related:** free list, generational index, memory pool, deferred destruction
**Plain:** Instead of deleting objects and creating new ones, the game keeps finished objects and reuses them. This avoids constant memory requests when things like bullets appear and vanish often.
**Simple:** A bowling alley reuses the same balls. After one rolls back, the next player picks it up instead of buying a new one.

### deferred destruction (destroy queue)
**Meaning:** Collecting destroy requests during a frame and actually freeing entities at a safe point, so systems can keep valid references mid-pass.
**Usage:** "The deferred destruction queue frees marked entities after all systems finish."
**Related:** object lifetime, generational index, ECS world, deferred commands
**Plain:** During a frame, requests to remove objects are collected in a queue. The objects are actually removed later, at a safe moment, so other routines still holding them don't break mid-task.
**Simple:** Guests leave dirty plates on a tray. Dishes get washed only after everyone finishes eating.

### entity-parent link
**Meaning:** The stored parent-child relationship in the entity/scene data that defines transform and lifecycle inheritance.
**Usage:** "The entity-parent link lets attaching a weapon to a hand inherit its motion."
**Related:** transform hierarchy, scene graph node, socket, persistent entity
**Plain:** The game stores which object is the parent of another. The child then follows the parent's movement and is removed along with it.
**Simple:** A sword placed in a knight's hand swings whenever the arm swings.

### socket (attach point)
**Meaning:** A named transform point on a skeleton or mesh used to attach other objects (weapons, effects) that follow animation.
**Usage:** "Attach the muzzle flash to the weapon socket so it tracks the barrel bone."
**Related:** skeletal hierarchy, entity-parent link, transform hierarchy, scene graph
**Plain:** A socket is a named point on a character's skeleton or a model where other objects attach. Attached objects follow the animation automatically.
**Simple:** A keychain ring on a backpack strap. Whatever you clip on bounces with the bag as you walk.

### skeletal hierarchy
**Meaning:** The joint tree of a skinned mesh whose transforms drive vertex deformation each animation frame.
**Usage:** "Update the skeletal hierarchy before skinning so poses render correctly."
**Related:** socket, transform hierarchy, animation, scene graph node
**Plain:** A skeletal hierarchy is the tree of joints inside an animated character. Each frame, how each joint moves bends the character's surface along with it.
**Simple:** Move a puppet's shoulder and its elbow, wrist and hand follow, pulling the cloth sleeve with them.

### composition over inheritance
**Meaning:** The ECS principle of building behavior from composed components rather than class hierarchies, avoiding deep inheritance trees.
**Usage:** "Composition over inheritance means adding flight is one more component, not a subclass."
**Related:** component, entity, prefab, hybrid ECS
**Plain:** Instead of building behavior through family trees of classes (code types that inherit from others), objects get abilities by attaching small parts. Adding a new ability means adding a part.
**Simple:** A toy robot gets wings by clipping on a wing piece, not by buying a whole new flying robot.

### hybrid ECS
**Meaning:** An architecture mixing ECS components with optional inheritance or OOP objects where the data-oriented benefits matter less.
**Usage:** "A hybrid ECS keeps UI widgets OOP but gameplay entities pure ECS."
**Related:** ECS world, component, composition over inheritance, scene graph
**Plain:** A hybrid design uses small attachable parts for most game objects but keeps traditional object-style code where speed matters less, such as menus.
**Simple:** A kitchen uses a fast assembly line for burgers, but the chef still hand-makes the rare special dessert.

### data-oriented design (DOD)
**Meaning:** Structuring data as contiguous, cache-friendly arrays processed by systems, optimizing for memory bandwidth over object elegance.
**Usage:** "Data-oriented design put all transforms in one array and halved our update time."
**Related:** struct of arrays, chunked storage, archetype, cache locality
**Plain:** Data is laid out in long, tightly packed lists that routines sweep through in order. This favors fast memory access over neat code organized around individual objects.
**Simple:** Instead of each student keeping their own grades, the teacher keeps one list. Averaging the class takes one quick pass.

### component query (query)
**Meaning:** A request for all entities possessing a given set of components, the basic way systems find their working set.
**Usage:** "Query the world for entities with Health and AIState to run combat logic."
**Related:** view, archetype, ECS world, system
**Plain:** A component query asks for every object that has a certain set of parts. This is the basic way game routines find the objects they work on.
**Simple:** A teacher says, 'Everyone with a red shirt and glasses, stand up.' Only those kids stand.

### view
**Meaning:** An iterable projection of query results giving typed access to each matched entity's components during iteration.
**Usage:** "The view yields entity plus Position and Velocity refs for each match."
**Related:** component query, archetype, system, chunked storage
**Plain:** A view is a list built from a query's results that you can loop over. For each matching object, it gives direct access to the parts you asked for.
**Simple:** A librarian hands you each matching book open to the two pages you wanted.

### tag component (marker component)
**Meaning:** A zero-data component whose presence alone marks entities for queries, e.g., "isEnemy" or "needsUpdate".
**Usage:** "Add a tag component so the cleanup system only touches stale entities."
**Related:** component, component query, ECS world, prefab
**Plain:** A tag component holds no data. Just having it marks an object, like 'is enemy' or 'needs update', so queries can find it.
**Simple:** You stick a gold star on certain homework. The star says nothing else, but it lets you pick those out fast.

### singleton component
**Meaning:** A component that exists exactly once per world, holding global state like game time, score or the spawn table.
**Usage:** "Store the match clock in a singleton component every system can read."
**Related:** ECS world, component, persistent entity, frame state
**Plain:** A singleton component exists exactly once in the whole game world. It holds shared, global information like game time or score.
**Simple:** A classroom has one wall clock that every student checks.

### entity spawning (spawn)
**Meaning:** The API for creating entities with initial components, often from templates, scripts or level data.
**Usage:** "Spawn the pickup from the template with a randomized rotation."
**Related:** entity template, prefab, ECS world, component factory
**Plain:** Spawning creates a new game object with its starting parts already set. The starting setup often comes from templates, scripts or level files.
**Simple:** A vending machine drops out a fresh drink, already filled and labeled.

### scene instantiation
**Meaning:** Building runtime entities from serialized scene or prefab data, resolving references and applying overrides.
**Usage:** "Scene instantiation loads the level file and wires up all entity links."
**Related:** prefab, entity spawning, scene serialization format, GUID
**Plain:** Saved scene or prefab data is turned into live game objects. Links between objects get connected and per-copy changes get applied.
**Simple:** A furniture kit becomes a real shelf as you follow the instructions, joining the pieces where the labels match.

### world partitioning (subworlds)
**Meaning:** Splitting a world into independently updated or simulated regions so distant areas cost less per frame.
**Usage:** "World partitioning simulates the streamed district at full rate and the rest at low rate."
**Related:** zone-based streaming, ECS world, level streaming, LOD component
**Plain:** The world is split into regions that update separately. Faraway regions can be simulated less often, so they cost less each frame.
**Simple:** A city traffic control watches downtown closely and checks the quiet suburbs only now and then.

### LOD component
**Meaning:** A component selecting an object's detail level from distance, screen size or importance, driving mesh and animation swaps.
**Usage:** "The LOD component drops distant buildings to impostor meshes."
**Related:** octree, level of detail, component, spatial culling
**Plain:** An LOD (level of detail) component picks how detailed an object should look based on distance, screen size or importance. It then swaps in simpler models or animations.
**Simple:** Close up, a tree shows every leaf. Far away, it becomes a simple green blob you can't tell apart.

### frame interpolation (interpolation)
**Meaning:** Smoothing rendered transforms between fixed simulation steps so motion stays fluid at any render rate.
**Usage:** "Frame interpolation blends between the last two physics poses for render."
**Related:** fixed timestep, simulation clock, render clock, transform hierarchy
**Plain:** The game simulates movement in fixed steps, but the screen may refresh at a different rate. Frame interpolation draws positions between the last two steps so movement looks smooth.
**Simple:** A flipbook has few pages, but you sketch an in-between drawing for each gap so the running dog looks smooth.

### data ownership (write authority)
**Meaning:** The rule that exactly one system writes each component, keeping parallel systems free of data races.
**Usage:** "Data ownership gives the movement system sole write access to Transform."
**Related:** read-write sets, system scheduler, thread safety contract, archetype
**Plain:** Each kind of data has exactly one routine allowed to change it. Routines running at the same time then can't overwrite each other's work.
**Simple:** Only the scorekeeper writes on the scoreboard. Players can look, but nobody else touches the chalk.

### spatial partitioning (spatial index)
**Meaning:** Organising objects by position in a structure such as a grid, quadtree, octree, BVH or BSP so queries like collision, visibility and nearest neighbour only examine nearby objects instead of all of them.
**Usage:** "Raycasts got fast once we put static geometry in a BVH instead of testing every mesh."
**Related:** quadtree, octree, spatial hashing, grid broadphase
**Plain:** Sorting things in a game world by where they are, so the computer only checks things near a spot instead of everything everywhere.
**Simple:** Finding a friend's house by first going to the right street, not knocking on every door in the city.

### ECS baking (authoring to runtime conversion)
**Meaning:** Converting editor-friendly authoring objects and components into optimised runtime entity-component data in a build or editor step, so the shipped game loads compact data without authoring-only logic.
**Usage:** "The baker strips the editor gizmos and writes just the runtime components into the subscene."
**Related:** ECS (entity-component-system), asset cooking, archetype (archetype, archt)
**Plain:** Turning the easy-to-edit version of game objects into a compact form that runs fast, before the game ships.
**Simple:** Writing a recipe with notes and sketches, then printing a short card to use in the kitchen.

### change detection (ECS change filters)
**Meaning:** An ECS feature that tracks when components were last written, using per-chunk version numbers or per-component change ticks, so systems can skip entities whose data has not changed since the system last ran.
**Usage:** "Add a changed filter so the transform sync only touches entities that actually moved."
**Related:** ECS (entity-component-system), dirty flag, component query (query)
**Plain:** Keeping track of which data has changed so the game only redoes work for those things.
**Simple:** A teacher marks only the homework pages with a new sticky note, not every page.

### component mask (signature bitset)
**Meaning:** A bitset in which each bit stands for one component type, describing which components an entity has or a query needs, so matching entities to systems becomes a fast bitwise AND.
**Usage:** "The query just ANDs its component mask with each archetype's mask."
**Related:** archetype (archetype, archt), component type registry (type id), bitmask
**Plain:** A row of on-off switches, one per kind of data, showing at a glance which pieces an object has.
**Simple:** A punch card with holes only where you qualify; hold it up to see if it matches.

### entity command buffer (ECB, deferred structural changes)
**Meaning:** A queue of entity creations, destructions and component additions or removals recorded during parallel jobs and played back later at a safe sync point, because structural changes cannot happen while entities are being iterated.
**Usage:** "You can't destroy entities inside the job; record it into the command buffer and play it back after."
**Related:** structural change (ECS), ECS (entity-component-system), deferred destruction (destroy queue)
**Plain:** A list of changes to game objects that is written down during busy work and carried out later, at a safe moment.
**Simple:** Writing changes on sticky notes during the meeting and updating the plan once everyone has left.

### persistent level and sublevels (streaming levels)
**Meaning:** An engine model in which the loaded world consists of one always-loaded persistent level holding core actors and rules, plus sublevels that are streamed in and out for regions, lighting or gameplay layers.
**Usage:** "Keep the game rules in the persistent level and put the town interior in a streamed sublevel."
**Related:** level streaming, scene (level, map), world partition (grid-based world streaming)
**Plain:** A game world made of one base area that is always loaded plus extra pieces that are loaded and unloaded as needed.
**Simple:** A stage that is always there, with scenery flats slid on and off for each scene.

### structural change (ECS)
**Meaning:** Adding or removing an entity or one of its components, which in an archetype-based ECS moves the entity's data to a different chunk; it is expensive and requires a sync point, so it is deferred and batched.
**Usage:** "Toggling the Stunned tag every frame causes structural changes; use an enableable component instead."
**Related:** archetype switching (migration), entity command buffer (ECB), enableable components
**Plain:** Changing which kinds of data an object has, which forces the system to move it to a different storage spot.
**Simple:** Changing a pupil's subject means moving them to another classroom, not just handing over a new book.

### uniform grid (spatial grid)
**Meaning:** A spatial structure dividing the world into fixed-size cells, each listing the objects inside it, so neighbour and range queries only check nearby cells; simple and fast for evenly distributed objects of similar size.
**Usage:** "A uniform grid with 10-metre cells is plenty for the crowd; no need for a tree."
**Related:** spatial hashing, octree, broad phase
**Plain:** Splitting the map into equal squares so the game only checks things in nearby squares when looking for neighbours.
**Simple:** Finding a seat neighbour by checking only your own and adjacent rows, not the whole stadium.

### cleanup component (system state component)
**Meaning:** An ECS component that stays on an entity after the entity is destroyed, keeping it alive in a stripped-down form until a system notices, releases related resources such as handles or native objects, and removes the component.
**Usage:** "Add a cleanup component so the audio system can stop the looping sound when the entity dies."
**Related:** ECS (entity-component-system), deferred destruction (destroy queue), component hooks and observers
**Plain:** A tag that keeps a removed object around just long enough for the game to tidy up anything it was using.
**Simple:** A hotel room stays booked after checkout until housekeeping has cleaned it.

### component hooks and observers (on add, on remove)
**Meaning:** Callbacks that an ECS runs when a component is added to, removed from or changed on an entity, letting code react to lifecycle events, such as registering a physics body, without polling every frame.
**Usage:** "Register the collider with the physics world in an on-add hook instead of scanning every frame."
**Related:** observer pattern (observer pattern), ECS (entity-component-system), callback registration
**Plain:** Small pieces of code that run automatically when a piece of data is added to or removed from a game object.
**Simple:** A shop door chime that rings whenever someone enters or leaves.

### enableable components (component enable bits)
**Meaning:** ECS components that can be switched on or off per entity with a flag, so queries skip disabled ones, giving a cheap toggle that avoids the cost of adding or removing the component as a structural change.
**Usage:** "Make Stunned enableable; flipping the bit is far cheaper than adding and removing it."
**Related:** structural change (ECS), component query (query), ECS (entity-component-system)
**Plain:** Pieces of object data that can be switched off and on with a simple switch instead of being removed and re-added.
**Simple:** Flipping a light switch instead of unscrewing and replacing the bulb.

### entity relationships (ECS pairs, relations)
**Meaning:** First-class links between entities in an ECS, such as child-of, targets or owned-by, stored as special components or pairs that can be queried, so hierarchies and graphs need no hand-maintained entity references.
**Usage:** "Model the parent link as a ChildOf relationship so we can query all children of a ship."
**Related:** ECS (entity-component-system), scene graph, entity handle (typed handle)
**Plain:** Built-in links between game objects, like parent and child, that the system can search directly.
**Simple:** A family tree where you can instantly ask, 'Who are this person's children?'

### k-d tree (k-dimensional tree)
**Meaning:** A binary space-partitioning tree that splits points along alternating axes at each level, enabling fast nearest-neighbour and range queries; best for mostly static point sets such as spawn points or photon maps.
**Usage:** "Build a k-d tree over the cover points so the AI can find the nearest one quickly."
**Related:** binary space partitioning (BSP), octree, Bounding Volume Hierarchy (BVH)
**Plain:** A way to sort points in space by repeatedly cutting the area in half, so the closest point can be found quickly.
**Simple:** Finding a word in a dictionary by opening halfway, then halfway again, each time narrowing down.

### loose octree
**Meaning:** An octree whose cells are enlarged, often to twice their size, so they overlap; each object goes into the deepest cell that contains it entirely, so moving objects rarely change nodes and never sit stuck at high levels.
**Usage:** "Switch to a loose octree; small moving objects keep getting stuck in the root node."
**Related:** octree, Bounding Volume Hierarchy (BVH), uniform grid
**Plain:** A way of sorting objects in 3D space into nested boxes, where the boxes are made a bit bigger so moving things rarely need to be re-sorted.
**Simple:** Using slightly oversized storage bins, so items that shift a little still fit in the same bin.

### seamless travel (seamless level transition)
**Meaning:** Switching between maps or levels without a hard disconnect or blank loading screen, by loading a small transition map while the next one streams in and carrying chosen objects, such as players and their state, across.
**Usage:** "Use seamless travel between rounds so clients don't disconnect and reconnect."
**Related:** level streaming, additive scene loading, loading screen
**Plain:** Moving from one game map to the next without dropping players or showing a blank waiting screen.
**Simple:** Changing trains at a station by walking across the platform instead of leaving and buying a new ticket.

### shared component (ECS)
**Meaning:** An ECS component whose single value is shared by many entities and used to group them into the same chunks, such as a render mesh or team, so systems can process each group together; changing it moves the entity.
**Usage:** "Render mesh is a shared component, so all entities with the same mesh sit in the same chunks."
**Related:** archetype (archetype, archt), chunk, flyweight pattern
**Plain:** A piece of data that many game objects share, used to keep similar objects grouped together for faster processing.
**Simple:** Sorting pupils by school uniform colour so each colour group can be counted at once.

### potentially visible set (PVS)
**Meaning:** Precomputed data that records, for each region or cell of a level, which other regions could possibly be seen from it, letting the renderer skip everything else cheaply at runtime; common in indoor and corridor levels.
**Usage:** "Rebuild the PVS after moving that wall; the room behind it is getting culled."
**Related:** occlusion culling, portal culling, binary space partitioning (BSP)
**Plain:** A list made ahead of time of which areas can possibly be seen from each place, so the game skips drawing the rest.
**Simple:** In a house, from the kitchen you can only see the hall and dining room, so ignore the bedrooms.

### slot map (handle map)
**Meaning:** A container that stores values in an array and returns keys made of an index and a generation counter. Lookups, inserts and removals take constant time, and a key to a removed item is detected instead of reaching a new item in the same slot.
**Usage:** "Store projectiles in a slot map so a stale handle returns nothing instead of someone else's bullet."
**Related:** generational index, sparse set, entity handle, handle-based references
**Plain:** A storage system that gives out numbered tickets. If the item is gone, the old ticket is recognized as invalid even when the place is used again.
**Simple:** A cloakroom ticket with today's date: yesterday's number 12 doesn't get you today's coat.

### EnTT (C++ ECS library)
**Meaning:** A header-only C++ entity component system library built around sparse sets, also offering events, reflection and resource handling. Common in custom engines, and used in Minecraft Bedrock Edition.
**Usage:** "We use EnTT groups for the hot transform and velocity loop."
**Related:** sparse set, component pool, view, flecs
**Plain:** A free, ready-made building block that programmers use to organize all the objects in a game world efficiently.
**Simple:** Buying a well-designed shelving system instead of building every shelf from raw planks.

### Flecs (C and C++ ECS library)
**Meaning:** An open-source entity component system written in C with a C++ API, based on archetypes. It is known for built-in entity relationships, hierarchies, a rich query language and a web-based explorer.
**Usage:** "With Flecs we query every ship docked to a planet of this faction directly."
**Related:** archetype, entity relationships, component query, EnTT
**Plain:** A free toolkit for organizing game objects that is especially good at describing how objects are connected to each other.
**Simple:** A guest list that also records who came with whom, so you can ask for any family at once.

### cached query (query cache)
**Meaning:** An ECS query that remembers which archetypes match and is updated only when new archetypes appear. Repeated iteration becomes cheap, at the cost of some memory and slower archetype creation.
**Usage:** "Create the cached query once at startup, not inside the update function."
**Related:** component query, archetype, view, structural change
**Plain:** The system remembers where the matching items are instead of searching again every time.
**Simple:** After the first visit you know which aisles hold your groceries and go straight there.

### archetype fragmentation (chunk fragmentation)
**Meaning:** Having entities spread over many archetypes that each hold only a few, so memory chunks stay nearly empty and iteration loses its speed. Many tag combinations or shared component values are the usual cause.
**Usage:** "Unique shared values per unit caused archetype fragmentation: 4,000 chunks with one entity each."
**Related:** archetype, chunked storage, shared component, enableable components
**Plain:** Objects are sorted into so many small groups that almost every container is nearly empty. Going through them becomes slow.
**Simple:** Fifty moving boxes with one sock in each, instead of two boxes that are full.

### exclusive system (exclusive world access)
**Meaning:** An ECS system that gets full, direct access to the world and therefore can't run in parallel with any other. It is flexible, for example for scene loading, but every other system has to wait.
**Usage:** "Save loading is an exclusive system, so keep it out of the regular frame."
**Related:** system scheduler, read-write sets, structural change, entity command buffer
**Plain:** A piece of work that may touch everything, so all other work has to stop while it runs.
**Simple:** Polishing the whole dance floor: it only works while nobody is dancing.

### system order ambiguity (ambiguity detection)
**Meaning:** Two ECS systems that access the same data, at least one writing, without a declared order between them. The scheduler may choose either order, so results can differ between runs; some engines can report such pairs.
**Usage:** "Turn on ambiguity detection, movement and knockback fight over velocity."
**Related:** system ordering constraints, read-write sets, system scheduler, determinism
**Plain:** Two steps change the same thing, and nobody said which comes first. The result can differ from one time to the next.
**Simple:** A recipe that lists salting and tasting without saying which comes first.

### entity remapping (entity reference remapping)
**Meaning:** Replacing entity IDs stored inside components when a scene or prefab is loaded, copied or streamed in, because the new entities get different IDs. Forgotten fields then point to the wrong entity.
**Usage:** "The cloned turret aims with the original's barrel; that field is missing from entity remapping."
**Related:** entity handle, scene instantiation, prefab, serialized script state
**Plain:** When a group of linked objects is copied, all links are updated to point at the copies instead of the originals.
**Simple:** Photocopying a family tree for new people: every "child of" line must name the new parents.

### dynamic AABB tree (dynamic bounding volume tree)
**Meaning:** A binary tree of bounding boxes that supports inserting, moving and removing objects at runtime. Boxes are stored slightly enlarged so small movements need no update. Common in physics broadphases and spatial queries.
**Usage:** "Moving objects go in the dynamic AABB tree, static geometry gets its own prebuilt one."
**Related:** bounding volume, spatial partitioning, octree, uniform grid
**Plain:** Objects are sorted into boxes within larger boxes, and moving objects can change place quickly. It helps to find what is near what.
**Simple:** Parcels in crates in containers, with some padding so a parcel can shift without repacking the ship.

### streaming source (streaming origin)
**Meaning:** A point, usually the player or camera, around which world cells are loaded and unloaded. Extra sources can be placed ahead of time, for example at a teleport target, so the area is ready on arrival.
**Usage:** "Add a second streaming source at the fast travel point before the fade out."
**Related:** zone-based streaming, level streaming, world partitioning, priority loading
**Plain:** The spot in a game world around which everything must be loaded. Usually that is where the player stands.
**Simple:** The circle of light around a person with a lantern: whatever is near them becomes visible.

### entity component system (ECS architecture)
**Meaning:** An architecture where an entity is only an ID, components are plain data attached to it, and systems are functions that process every entity with a given set of components. Keeping data grouped by component helps the CPU cache and makes it easier to run systems in parallel.
**Usage:** "Bullets are just position and velocity components, one system moves all of them."
**Related:** archetype, component-based architecture (GameObject-component), data-oriented design (DOD), system scheduler (sched)
**Plain:** A way to organize a game where things are just numbers, their properties are stored in lists, and separate routines update everything that has certain properties. ECS stands for entity component system.
**Simple:** A school keeps students as ID numbers, with separate lists for grades and bus routes. The bus planner reads only the bus list.

### component-based architecture (GameObject-component)
**Meaning:** A design where a game object is a container that gets its behavior from attached parts, such as a renderer, a collider or a health script. Unlike a full ECS, each component usually holds both its data and its logic and belongs to one object.
**Usage:** "Don't subclass the door, just add the interactable and health components to it."
**Related:** composition over inheritance, entity component system (ECS architecture), prefab
**Plain:** Game objects are assembled from building blocks. Each block adds one ability, such as being visible, being solid or taking damage.
**Simple:** A power drill with swappable heads. The same handle becomes a screwdriver or a sander depending on what you clip on.

### root node (root object)
**Meaning:** The topmost node of a scene or hierarchy, which has no parent inside it and from which every other node descends. Moving, hiding or removing the root affects the whole tree, and its position usually serves as the reference point when the scene is placed elsewhere.
**Usage:** "The prefab spawns off-center because the meshes aren't at zero relative to the root."
**Related:** scene graph node (scene node), prefab, local-to-world transform
**Plain:** The one item at the top of a scene that everything else hangs from.
**Simple:** The trunk of a tree: dig it up and replant it, and every branch and leaf goes with it.

### dangling object reference (stale reference)
**Meaning:** A stored pointer or handle to a game object that has since been destroyed. Using it can crash the game or silently act on an unrelated object that now occupies the same slot, which generation-checked handles or weak references are designed to detect.
**Usage:** "The missile still holds its dead target, check that the handle is alive before reading the position."
**Related:** generational index (handle versioning), weak reference (weak pointer), use-after-free, deferred destruction (destroy queue)
**Plain:** Part of the game still remembers something that no longer exists and tries to use it. That often causes crashes or strange behavior.
**Simple:** Calling a friend's old phone number after it was given to someone else. Somebody answers, but not the person you meant.

### bundle (component bundle)
**Meaning:** A named group of components that are added to an entity in one step because they belong together, such as everything a projectile needs. The term is used in some ECS libraries, and it saves repetition and avoids entities missing a required part.
**Usage:** "Spawn it with the enemy bundle so nobody forgets the health component again."
**Related:** tag component (marker component), entity template, archetype switching (migration)
**Plain:** A ready-made set of properties that is handed to a new game object all at once.
**Simple:** A first aid kit: you grab one box instead of collecting bandages, tape and scissors one by one.

### ECS resource (global ECS data)
**Meaning:** A single shared piece of data in an ECS world that belongs to no entity, such as the current time, input state or game settings. Systems declare whether they read or write it, so the scheduler knows which of them can safely run together.
**Usage:** "Gravity doesn't need to be a component, put it in a resource."
**Related:** singleton component, ECS world (world), read-write sets (system dependency declaration)
**Plain:** Information that exists once for the whole game world, which any routine can look up.
**Simple:** The single clock on a classroom wall: everyone reads the same one instead of each desk having its own.

### ECS events (event reader, event writer)
**Meaning:** Typed messages that one ECS system writes and other systems read later, such as a damage or collision notice. Readers keep track of what they have already seen, and events are usually kept only briefly, so the order of systems matters.
**Usage:** "Collision writes a hit event, and the sound and score systems each read it on their own."
**Related:** event bus (message bus), system ordering constraints, reactive systems (event-driven triggers)
**Plain:** Short notes that one part of the game leaves for others: something happened, react if you care.
**Simple:** A note on a shared whiteboard. Several people read it and act, and it gets wiped soon afterwards.

### iteration order dependence
**Meaning:** A bug or hidden rule where results change with the order in which entities or systems are processed. In an ECS that order can shift when components are added or removed or work runs in parallel, which breaks replays and lockstep multiplayer.
**Usage:** "Whoever gets processed first wins the pickup, and after a respawn that order flips."
**Related:** determinism, system order ambiguity (ambiguity detection), deterministic lockstep
**Plain:** The outcome depends on which game object happened to be handled first, even though nobody decided that order on purpose.
**Simple:** Handing out the last slice of cake to whoever stands first in a line that reshuffles itself every time.

### array of structures of arrays (AoSoA)
**Meaning:** A memory layout that splits data into small fixed-size blocks, often matching the SIMD width, and inside each block stores every field as its own short array. It combines easy vector loading with keeping one entity's fields close together.
**Usage:** "We pack particles in blocks of eight, all the x values, then all the y values."
**Related:** struct of arrays (SoA), array of structures (AoS), SIMD (vector instructions, SSE, AVX, NEON), data locality
**Plain:** A way of arranging data so the processor can grab several similar numbers at once, without scattering the details of one object all over memory.
**Simple:** Egg cartons in a crate: eggs are grouped by the dozen, which is easier to grab than loose eggs or one giant tray.

### mass entity simulation (crowds, swarms)
**Meaning:** Simulating thousands or more of simple units, such as pedestrians, birds or soldiers, usually with ECS or other data-oriented code. The engine processes them in batches across cores and gives distant ones fewer updates and simpler animation.
**Usage:** "The crowd can't be individual actors, move it to the mass simulation and only promote the ones near the camera."
**Related:** data-oriented design (DOD), LOD component, spatial hashing, time slicing (amortized update)
**Plain:** Showing huge numbers of characters at once by giving each one very simple rules and handling them in bulk.
**Simple:** A teacher doesn't give a stadium of people individual directions. Whole sections get one instruction, and only nearby faces get personal attention.

### entity serialization (world save)
**Meaning:** Writing the entities of a running world and their component data into a file or byte stream, and rebuilding them later. References between entities must be stored as stable IDs and remapped on load, and old saves need handling when components change.
**Usage:** "After loading, the turrets aim at nothing because we saved raw entity IDs without remapping them."
**Related:** entity remapping (entity reference remapping), serialized script state, scene serialization format
**Plain:** Saving everything in the game world to disk so it can be put back exactly as it was.
**Simple:** Photographing and labeling a half-built model before packing it away, so you can set it up again with the same pieces connected.

### spatial query (radius query, nearest neighbor)
**Meaning:** A question about location, such as which enemies are within ten meters or which pickup is closest. The engine answers it with a spatial index like a grid or tree, so only objects in nearby regions are checked instead of the whole world.
**Usage:** "The explosion loops over every entity, use a radius query on the grid instead."
**Related:** spatial partitioning (spatial index), uniform grid (spatial grid), k-d tree (k-dimensional tree), octree
**Plain:** Asking the game "what is close to this spot?" and getting an answer without looking at everything.
**Simple:** To find a nearby café on a map, you look at the squares around you, not at every street in the country.

### chunk loading (voxel chunks)
**Meaning:** Splitting a voxel world into blocks of fixed size and generating, loading and meshing only those around the player, while distant ones are saved and unloaded. The heavy work is usually done on worker threads to avoid hitches when moving.
**Usage:** "Loading a chunk takes too long on the main thread, generate the data in a job and only upload the mesh there."
**Related:** streaming source (streaming origin), level streaming, job (task), multithreading (threading, multi-threading)
**Plain:** A block-based world is cut into pieces, and the game only keeps the pieces near you ready. New ones appear as you walk.
**Simple:** Unrolling only the part of a long paper map you're looking at and rolling up what's behind you.

### visibility flag (active state, enabled)
**Meaning:** A switch on an object or component that stops it from being drawn or updated while it stays in memory. Engines often separate visible from active, so a hidden object may still run logic or collide, and a parent's state usually affects its children.
**Usage:** "The door is invisible but still blocks the player, you hid the mesh and left the collider on."
**Related:** enableable components (component enable bits), object pooling (entity reuse), spatial culling
**Plain:** An on/off switch for a thing in the game. Switched off, it's still there in the background and can come back instantly.
**Simple:** A stage prop behind the curtain: the audience can't see it, but it doesn't have to be built again.

### scene dependency (cross-scene reference)
**Meaning:** A link from an object in one scene or level to something in another, such as a switch that opens a door stored elsewhere. Because scenes load separately, the target may be missing, so engines use indirect IDs or events and check before use.
**Usage:** "The lever points straight at a door in the other sublevel, it's null whenever that one isn't streamed in."
**Related:** hard and soft asset references, level streaming, persistent level and sublevels (streaming levels)
**Plain:** Something in one part of the world relies on something in another part that may not be loaded yet.
**Simple:** A recipe that says "use the sauce from book two". If book two is still in the shop, you're stuck.

### render layer (object layer)
**Meaning:** A label or bit assigned to an object that decides which cameras draw it and which lights affect it. It is used to separate things such as first-person arms, minimap icons or editor helpers from the rest of the scene.
**Usage:** "Put the minimap markers on their own layer so the main camera skips them."
**Related:** bitmask (flags, layer mask), spatial culling, render pass (pass)
**Plain:** A category tag that says who gets to see an object inside the game.
**Simple:** Invisible ink that only shows under a special lamp: one viewer sees the marks, another sees a blank page.
