# Physics engine

The parts of a physics engine and how they work.

### physics engine (simulation engine)
**Meaning:** The engine subsystem that moves bodies each step, finds which ones collide and resolves those contacts, and answers queries such as raycasts. Game code talks to it through bodies, shapes and callbacks, and its world is usually kept separate from the rendered scene.
**Usage:** "Don't set the crate's position every frame, let the physics engine move it and read the result."
**Related:** rigid body (rigidbody), collision detection, constraint solver (sequential impulses), physics tick (fixed update, physics process)
**Plain:** The part of the game that makes things fall, bounce and bump into each other. Without it, objects would pass straight through walls.
**Simple:** You kick a ball in a game and it arcs, hits a wall and rolls back. The physics engine worked out that path.

### rigid body (rigidbody)
**Meaning:** An object the physics engine treats as one solid piece that never bends, with mass, velocity and rotation. The engine updates its position from forces and contacts, and the visible model simply follows it.
**Usage:** "Give the barrel a rigidbody so it rolls when the explosion hits it."
**Related:** collider (collision shape), static, kinematic and dynamic bodies, mass and inertia tensor, soft body
**Plain:** A solid object that can be pushed, fall and spin but keeps its shape. Crates and stones in games are usually built this way.
**Simple:** A brick thrown on the floor. It tumbles and bounces, but it stays brick-shaped.

### static, kinematic and dynamic bodies
**Meaning:** The three usual body types. Static bodies never move and are cheap, kinematic bodies are moved by code or animation and push others without being pushed back, and dynamic bodies are moved by forces and collisions.
**Usage:** "The elevator should be kinematic, otherwise the crates standing on it will shove it around."
**Related:** rigid body (rigidbody), character controller (kinematic character), collision response
**Plain:** Physics objects come in three kinds: ones that never move, ones the game moves on a set path, and ones that react freely to pushes.
**Simple:** A wall stays put, an escalator moves on its own no matter who stands on it, and a beach ball goes wherever it gets hit.

### collider (collision shape)
**Meaning:** The invisible shape the physics uses for contacts and queries, usually a box, sphere, capsule or convex shape that only roughly matches the visible model. Simple shapes are much faster and behave more predictably than detailed meshes.
**Usage:** "You can't walk through that door because its collider is wider than the model."
**Related:** compound collider, triangle mesh collider (trimesh, concave collider), trigger volume (sensor, overlap area), physics debug draw (collider view)
**Plain:** A hidden simple shape around a game object that decides where you bump into it. It can differ from what you see.
**Simple:** A character may look detailed, but the game pushes around an invisible pill-shaped capsule in their place.

### collision detection
**Meaning:** The part of each physics step that works out which shapes touch or overlap, and where. Engines do it in two stages, a cheap search for nearby pairs and then an exact test, so not every object is compared with every other one.
**Usage:** "Collision detection takes most of the physics time with all that debris lying around."
**Related:** broad phase (broadphase), narrow phase (narrowphase), collision response, continuous collision detection (CCD)
**Plain:** The game keeps checking which things are touching each other. It must do this very fast, many times a second.
**Simple:** On a dance floor you only watch for bumps with the people right next to you, not with someone across the room.

### collision response
**Meaning:** What the physics does after a contact is found: it changes velocities and pushes overlapping bodies apart, taking mass, friction and bounciness into account. Game code can add its own reaction, such as damage or a sound, through collision events.
**Usage:** "Detection works, but the response is too bouncy, the boxes jump apart when they stack."
**Related:** collision detection, constraint solver (sequential impulses), physics material (friction, restitution), collision events (enter, stay, exit)
**Plain:** This is how things react once they hit: they stop, slide or bounce. Heavier objects get moved less than light ones.
**Simple:** A billiard ball hits another. The first slows down and the second rolls away.

### broad phase (broadphase)
**Meaning:** The first, cheap pass of collision detection that uses bounding boxes to list pairs that might be touching. It throws out the vast majority of far-apart pairs before any exact test runs.
**Usage:** "The broad phase struggles because one giant trigger overlaps almost everything in the level."
**Related:** narrow phase (narrowphase), sweep and prune (sort and sweep), bounding volume hierarchy (BVH), collision detection
**Plain:** A quick first check that finds which objects are close enough to possibly touch. Only those get looked at carefully.
**Simple:** Before matching socks closely, you sort them by color. Only socks in the same pile can be a pair.

### narrow phase (narrowphase)
**Meaning:** The exact test run on each candidate pair from the broad phase, using the real collision shapes. It decides whether they touch and produces contact points, normals and penetration depth for the solver.
**Usage:** "Mesh against mesh is killing the narrow phase, swap those colliders for convex shapes."
**Related:** broad phase (broadphase), contact manifold, GJK algorithm (Gilbert-Johnson-Keerthi), separating axis theorem (SAT)
**Plain:** The careful second check on objects that are near each other. It finds whether they really touch and exactly where.
**Simple:** Two cars park very close. From far away they seem to touch, so you walk up and check for the gap.

### sweep and prune (sort and sweep)
**Meaning:** A broad phase method that sorts the start and end of each bounding box along an axis and only pairs boxes whose ranges overlap. Because objects move little between steps, the list stays nearly sorted and is cheap to update.
**Usage:** "Sweep and prune works fine here until everything piles up along the same axis."
**Related:** broad phase (broadphase), bounding volume hierarchy (BVH), collision detection
**Plain:** A way to find close objects by lining them up from left to right. Only neighbors that overlap in that line need a closer look.
**Simple:** To find meetings that clash, sort them by start time and compare each one only with those that begin before it ends.

### bounding volume hierarchy (BVH)
**Meaning:** A tree of boxes nested inside bigger boxes around objects or triangles. Collision checks and raycasts skip a whole branch as soon as they miss its box, and engines refit or rebuild the tree as things move.
**Usage:** "Raycasts against the city are fast because the static geometry is in a BVH."
**Related:** broad phase (broadphase), raycast, acceleration structure (BLAS, TLAS), sweep and prune (sort and sweep)
**Plain:** Objects are grouped in boxes within boxes. If you miss a big box, you can ignore everything inside it.
**Simple:** Looking for a spoon, you skip the whole bedroom, go to the kitchen, then to one drawer.

### GJK algorithm (Gilbert-Johnson-Keerthi)
**Meaning:** A narrow phase algorithm that finds whether two convex shapes overlap, or how far apart they are. It only needs each shape to report its farthest point in a given direction, so one routine handles boxes, capsules and hulls.
**Usage:** "We use GJK for the distance check, so adding a new convex shape only means writing its support function."
**Related:** EPA (expanding polytope algorithm), separating axis theorem (SAT), convex hull (convex decomposition), narrow phase (narrowphase)
**Plain:** A clever method for telling whether two solid shapes without dents touch. It works for many kinds of shapes without special code for each pair.
**Simple:** You judge the gap between two rocks by feeling for their nearest sides, not by measuring every bump.

### EPA (expanding polytope algorithm)
**Meaning:** An algorithm that takes over when GJK reports an overlap and finds the penetration depth and direction of two convex shapes. The physics uses that result to push the bodies apart.
**Usage:** "GJK says they overlap, but EPA returns a bad normal when the boxes are barely touching."
**Related:** GJK algorithm (Gilbert-Johnson-Keerthi), narrow phase (narrowphase), collision response, contact manifold
**Plain:** Once two objects have sunk into each other, this works out how deep and which way to push them apart.
**Simple:** Two stuck drawers overlap in a drawing. You find the shortest direction to slide one so they are clear of each other.

### separating axis theorem (SAT)
**Meaning:** A rule that two convex shapes do not overlap if there is an axis on which their shadows leave a gap. Engines test a limited set of axes, mainly face normals and edge combinations, which works well for boxes and polygons.
**Usage:** "For the 2D hitboxes a SAT test is enough, no need for anything fancier."
**Related:** GJK algorithm (Gilbert-Johnson-Keerthi), narrow phase (narrowphase), convex hull (convex decomposition)
**Plain:** If you can find any direction from which you see daylight between two solid shapes, they are not touching.
**Simple:** Hold two blocks near a lamp. If their shadows on the wall have a gap between them, the blocks aren't touching.

### contact manifold
**Meaning:** The set of contact points, with a shared normal and depth information, that describes how two bodies touch. Several points keep a resting box stable, and engines carry them over between steps to help the solver.
**Usage:** "The crate rocks because the manifold only has one point, we need the full face contact."
**Related:** narrow phase (narrowphase), constraint solver (sequential impulses), collision response, physics jitter
**Plain:** It is the list of spots where two objects touch. A few well-placed spots let an object rest without wobbling.
**Simple:** A table standing on one point would tip over. Four feet touching the floor keep it steady.

### constraint solver (sequential impulses)
**Meaning:** The part of the physics step that adjusts body velocities so contacts don't sink and joints stay connected. A sequential impulse solver fixes one constraint at a time and loops over them all repeatedly until the result is good enough.
**Usage:** "The chain stretches under load because the solver doesn't converge with such a heavy weight on the end."
**Related:** solver iterations, physics joint (hinge, slider, ball joint), contact manifold, position-based dynamics (PBD, XPBD)
**Plain:** The part that makes sure objects don't sink into each other and hinges don't come apart. It corrects small errors again and again.
**Simple:** Straightening a wobbly stack of plates: you nudge one, which shifts another, and go over the stack until it sits right.

### solver iterations
**Meaning:** How many times the constraint solver goes over all contacts and joints in one step. More iterations make stacks and chains stiffer and more stable but cost CPU time, so engines expose it as a setting, sometimes per body.
**Usage:** "Raise the solver iterations for the crane only, not for the whole world."
**Related:** constraint solver (sequential impulses), physics substepping, physics jitter
**Plain:** The number of correction rounds the game does to keep stacked and linked objects in place. More rounds look better but are slower.
**Simple:** Tightening the bolts of a wheel: one pass leaves some loose, and a few more passes make it firm.

### physics joint (hinge, slider, ball joint)
**Meaning:** A constraint that links two bodies, or a body and the world, and limits how they can move relative to each other. A hinge allows turning around one axis, a slider movement along one line and a ball joint rotation in all directions.
**Usage:** "Put a hinge joint on the door and limit the angle so it can't swing through the frame."
**Related:** constraint solver (sequential impulses), ragdoll, rigid body (rigidbody), solver iterations
**Plain:** A connection between two objects that only lets them move in certain ways, like a door on its hinges or a drawer on its rails.
**Simple:** Your shoulder can rotate in many directions, while a door only swings around its hinge.

### physics substepping
**Meaning:** Splitting one physics step into several smaller ones, each with its own integration and solving. It improves stability for fast objects, stiff joints and vehicles at the price of more CPU time.
**Usage:** "The suspension explodes at this spring strength, so run the car with substeps."
**Related:** physics tick (fixed update, physics process), solver iterations, tunneling (bullet through paper), vehicle physics (raycast vehicle)
**Plain:** The game calculates movement in several tiny moves instead of one big one. That keeps fast or springy things from going wild.
**Simple:** Walking down a dark staircase one step at a time is safer than jumping four steps at once.

### tunneling (bullet through paper)
**Meaning:** A collision bug where a fast or small object is on one side of a thin wall in one physics step and on the other side in the next, so no overlap is ever seen.
**Usage:** "Arrows go straight through the shield, classic tunneling."
**Related:** continuous collision detection (CCD), physics substepping, raycast, shape cast (sweep test, sphere cast)
**Plain:** Something moves so fast that the game never catches it touching the wall, so it passes right through.
**Simple:** A camera that takes one photo a second shows a car before a gate and then past it, never at the gate.

### continuous collision detection (CCD)
**Meaning:** Collision checking along the whole path a body travels during a step, not just at its end position. It stops fast objects from tunneling but costs more, so it is usually switched on only for bodies that need it.
**Usage:** "Enable CCD on the grenade, not on every pebble."
**Related:** tunneling (bullet through paper), shape cast (sweep test, sphere cast), physics substepping, collision detection
**Plain:** An extra check that follows a fast object along its route so it can't skip over a wall.
**Simple:** Instead of looking only at where a thrown ball landed, you trace its whole flight to see if a window was in the way.

### raycast
**Meaning:** A physics query that shoots an invisible line from a point in a direction and returns what it hits first, with position and surface normal. Games use it for hitscan weapons, ground checks, line of sight and mouse picking.
**Usage:** "Do a short raycast downward to see if the player is on the ground."
**Related:** shape cast (sweep test, sphere cast), overlap query, scene queries on the physics world, bounding volume hierarchy (BVH)
**Plain:** The game draws an invisible straight line and asks what it runs into first. That can tell whether an enemy can see you.
**Simple:** Pointing a laser pointer in a dark room: the red dot shows the first thing in that direction.

### shape cast (sweep test, sphere cast)
**Meaning:** A query that moves a whole shape, such as a sphere or capsule, along a path and reports the first thing it would hit. It catches ledges and gaps that a thin raycast slips past, for example for cameras and character movement.
**Usage:** "Use a sphere cast for the camera so it doesn't clip into wall corners."
**Related:** raycast, overlap query, continuous collision detection (CCD), character controller (kinematic character)
**Plain:** Like drawing a thick line instead of a thin one: the game checks whether something of a certain size could move that way without hitting anything.
**Simple:** Before carrying a sofa down a hall, you picture the whole sofa moving along it, not just a piece of string.

### overlap query
**Meaning:** A physics query that returns all colliders inside a given shape at this moment, without moving anything. Games use it to find who is caught in an explosion or whether there is room to stand up or spawn.
**Usage:** "Run an overlap sphere at the impact point and damage everything it returns."
**Related:** raycast, shape cast (sweep test, sphere cast), trigger volume (sensor, overlap area)
**Plain:** The game asks which objects are inside a certain area right now, such as everyone within reach of a blast.
**Simple:** You draw a circle on the ground and list everyone standing inside it at that second.

### trigger volume (sensor, overlap area)
**Meaning:** A collider that notices objects entering and leaving it but does not block them. Level designers use it to open doors, start cutscenes, set checkpoints or mark damage zones.
**Usage:** "The boss music starts when the player enters the trigger at the arena gate."
**Related:** collision events (enter, stay, exit), collider (collision shape), overlap query, collision layers and masks (collision filtering, collision matrix)
**Plain:** An invisible area that reacts when something walks into it, without stopping it.
**Simple:** A shop door sensor that chimes when you walk through but never gets in your way.

### collision layers and masks (collision filtering, collision matrix)
**Meaning:** Settings that put each collider into groups and say which groups it can touch or detect. They keep, for example, a player's own bullets from hitting the player and cut needless collision checks.
**Usage:** "Debris is on its own layer and only collides with the ground."
**Related:** broad phase (broadphase), collider (collision shape), raycast, trigger volume (sensor, overlap area)
**Plain:** Rules that say which kinds of things can bump into each other and which pass through one another.
**Simple:** At a sports center, the swimmers and the tennis players each have their own area, so a tennis ball never counts for the swimmers.

### collision events (enter, stay, exit)
**Meaning:** Calls from the physics into game code when a contact or overlap begins, continues or ends. Scripts use them for damage, sounds and pickups, and usually must handle several contacts per step and objects destroyed meanwhile.
**Usage:** "The coin plays its sound twice because both of the player's colliders fire the enter event."
**Related:** trigger volume (sensor, overlap area), collision response, lifecycle callback (ready, update, destroy hooks), callback
**Plain:** Messages the game sends when two things start touching, keep touching or come apart, so something can happen.
**Simple:** A doorbell rings when your finger lands on it, stays pressed while you hold, and releases when you let go.

### physics material (friction, restitution)
**Meaning:** A small set of surface values attached to a collider, mainly friction (how much it resists sliding) and restitution (how much it bounces). The engine combines the values of both touching surfaces by a configurable rule.
**Usage:** "Give the ice floor its own physics material with almost no friction."
**Related:** collider (collision shape), collision response, character controller (kinematic character)
**Plain:** It tells the game how slippery or bouncy a surface is, so ice and rubber behave differently.
**Simple:** A ball dropped on a trampoline jumps back up, but on a thick carpet it barely bounces.

### convex hull (convex decomposition)
**Meaning:** The tightest shape without dents that encloses a model, which the fast collision algorithms require. A model with hollows, such as a cup or an arch, is split into several convex pieces, known as convex decomposition.
**Usage:** "One hull fills in the archway, so run convex decomposition on it or the player can't walk through."
**Related:** GJK algorithm (Gilbert-Johnson-Keerthi), compound collider, triangle mesh collider (trimesh, concave collider), collider (collision shape)
**Plain:** A simplified wrapping around an object with all the dents filled in. Objects with holes are wrapped in several pieces instead.
**Simple:** Stretch cling film tightly around a toy: it bridges every gap between the parts that stick out.

### triangle mesh collider (trimesh, concave collider)
**Meaning:** A collision shape built from the actual triangles of a model, including hollows. It is accurate but costly and has no solid inside, so engines mainly allow or recommend it for static level geometry.
**Usage:** "Use a trimesh for the cave walls, but give the falling rocks convex shapes."
**Related:** convex hull (convex decomposition), heightfield collider (terrain collider), bounding volume hierarchy (BVH), static, kinematic and dynamic bodies
**Plain:** Collision that follows every surface of a model exactly. It is good for scenery that stays still, but heavy for moving objects.
**Simple:** A climbing wall with every bump modeled: exact to touch, but you wouldn't want to calculate it tumbling through the air.

### heightfield collider (terrain collider)
**Meaning:** A terrain collision shape stored as a regular grid of height values. The physics can jump straight to the cells under an object, which saves memory and time, but it cannot express caves or overhangs.
**Usage:** "The tunnel entrance needs a separate mesh, a heightfield can't have an overhang."
**Related:** triangle mesh collider (trimesh, concave collider), collider (collision shape), level of detail (LOD)
**Plain:** A cheap way to describe hilly ground: for each spot on a map, only the height is stored.
**Simple:** A sheet of squared paper with a height written in every square is enough to rebuild the hills, but not a cave underneath.

### compound collider
**Meaning:** Several simple shapes attached to one body that act as a single solid object. It approximates an irregular model, such as a table or a ship, far more cheaply than a detailed mesh.
**Usage:** "Make the hammer a compound collider, a box for the head and a capsule for the handle."
**Related:** collider (collision shape), convex hull (convex decomposition), mass and inertia tensor, rigid body (rigidbody)
**Plain:** A complicated object is built for collisions out of a few simple blocks stuck together.
**Simple:** A toy dog made of building blocks: a block for the body, one for the head and four for the legs, moving as one.

### mass and inertia tensor
**Meaning:** Mass sets how hard a body is to accelerate, and the inertia tensor describes how hard it is to spin around each axis. Engines usually compute both from the collision shapes, and odd values make joints and stacks unstable.
**Usage:** "The long plank spins like a top because someone overrode its inertia tensor."
**Related:** center of mass, rigid body (rigidbody), constraint solver (sequential impulses)
**Plain:** These numbers say how heavy an object is and how hard it is to get it turning.
**Simple:** Spinning a short stick in your hand is easy. A long pole of the same weight is much harder to get turning.

### center of mass
**Meaning:** The point where a body's mass balances. A force through it only pushes the body, while a force beside it also makes it rotate, so games often move it down to keep vehicles from rolling over.
**Usage:** "Lower the truck's center of mass or it'll flip on every corner."
**Related:** mass and inertia tensor, rigid body (rigidbody), vehicle physics (raycast vehicle), buoyancy
**Plain:** The balance point of an object. Where it sits decides how easily the object tips over or starts spinning.
**Simple:** A double-decker bus full of people upstairs sways more than one with everyone sitting below.

### semi-implicit Euler integration (symplectic Euler)
**Meaning:** The common way game physics advances a body: first update velocity from the forces, then update position with that new velocity. It is as cheap as plain Euler but much better at keeping springs and orbits from gaining energy.
**Usage:** "Swap those two lines so velocity updates first, that's semi-implicit Euler and the spring stops blowing up."
**Related:** Verlet integration, physics tick (fixed update, physics process), physics substepping
**Plain:** A simple recipe for moving objects step by step: work out the new speed, then use it to find the new place.
**Simple:** When cycling downhill, you first note how much faster you got this second, then work out how far that new speed carries you.

### Verlet integration
**Meaning:** A method that stores a point's current and previous position and derives its motion from the difference, without a separate velocity. It stays stable when positions are corrected directly, which suits ropes, cloth and hair.
**Usage:** "The rope is just Verlet points with a distance constraint between neighbors."
**Related:** position-based dynamics (PBD, XPBD), cloth simulation, semi-implicit Euler integration (symplectic Euler), soft body
**Plain:** Instead of remembering how fast a point moves, the game remembers where it was a moment ago and continues in that direction.
**Simple:** From two snapshots of a thrown ball, you can guess where it will be in the third: the same step again, plus a bit of gravity.

### position-based dynamics (PBD, XPBD)
**Meaning:** A simulation method that predicts where points will be and then moves them directly until constraints such as distances and collisions are satisfied. XPBD extends it so stiffness depends much less on the iteration count and time step.
**Usage:** "We do the cape with XPBD, so it doesn't turn to rubber when the iteration count drops."
**Related:** Verlet integration, cloth simulation, soft body, constraint solver (sequential impulses)
**Plain:** The game first lets the points drift, then pulls them back to where the rules allow, such as keeping neighbors a fixed distance apart.
**Simple:** Children holding hands in a line wander off a little, then shuffle back until every arm is the right length.

### sleeping bodies (physics sleep, islands)
**Meaning:** Bodies that have stayed nearly still for a while are put to sleep and skipped by the simulation until a contact, force or script wakes them. Touching bodies usually sleep and wake together as a group.
**Usage:** "The crate floats in the air after we delete the floor because it's asleep, wake it up."
**Related:** simulation island, rigid body (rigidbody), physics jitter
**Plain:** The game stops calculating things that are lying still, to save power. Bumping into them starts the calculations again.
**Simple:** A screen dims when nobody touches it and lights up again at the first tap.

### simulation island
**Meaning:** A group of bodies connected by contacts or joints that can affect each other and nothing outside the group. The physics engine can solve separate islands in parallel on different threads and put a whole island to sleep.
**Usage:** "The whole rubble pile is one huge island, so the solver can't spread it across cores."
**Related:** sleeping bodies (physics sleep, islands), constraint solver (sequential impulses), physics joint (hinge, slider, ball joint)
**Plain:** A bunch of objects that touch each other is handled as one group. Separate groups can be worked on at the same time.
**Simple:** Conversations at a party: each circle of people can chat on its own without waiting for the others.

### physics tick (fixed update, physics process)
**Meaning:** The regular step, at a fixed time interval independent of the frame rate, in which forces, movement and collisions are processed. It can run zero, one or several times per rendered frame, so physics code belongs in its callback.
**Usage:** "Apply the thrust in the fixed update, otherwise the rocket flies faster on faster machines."
**Related:** frame interpolation (interpolation), physics substepping, lifecycle callback (ready, update, destroy hooks), deterministic physics
**Plain:** The game's physics works to a steady beat, the same on fast and slow computers, no matter how many pictures are drawn.
**Simple:** A metronome keeps the same tempo whether the audience watches closely or only glances up now and then.

### physics jitter
**Meaning:** Visible trembling or stutter of objects that should move smoothly or rest. Typical causes are a physics rate out of step with the frame rate, colliders spawned inside each other, extreme mass ratios and too few solver iterations.
**Usage:** "The stacked boxes jitter, check whether they spawn slightly inside each other."
**Related:** frame interpolation (interpolation), solver iterations, sleeping bodies (physics sleep, islands), contact manifold
**Plain:** Objects shake or stutter when they should sit still or glide. It is a sign that the physics settings or shapes are off.
**Simple:** Two people trying to squeeze onto one chair keep shoving each other and never settle.

### character controller (kinematic character)
**Meaning:** A component that moves a player or enemy, usually as a capsule, using its own rules for walking, slopes, steps and sliding along walls. It queries the physics world without being tossed around like a free rigid body, which keeps controls responsive.
**Usage:** "The character controller can't climb that curb, raise the step height."
**Related:** static, kinematic and dynamic bodies, shape cast (sweep test, sphere cast), collider (collision shape)
**Plain:** The part that moves your game character so it walks up stairs and stops at walls the way players expect, not strictly like real physics.
**Simple:** A shopping cart goes where momentum takes it, but a character in a game should stop the moment you let go of the stick.

### ragdoll
**Meaning:** A character whose skeleton is turned into rigid bodies linked by joints with angle limits, so physics drives the animation. Engines switch to it on death or a heavy hit and may blend it with animation.
**Usage:** "When the guard dies, disable the animator and turn on the ragdoll."
**Related:** physics joint (hinge, slider, ball joint), rigid body (rigidbody), character controller (kinematic character)
**Plain:** A character that goes limp and tumbles according to physics instead of playing a prepared movement.
**Simple:** A puppet whose strings are cut: the limbs flop, but elbows and knees still only bend one way.

### cloth simulation
**Meaning:** Simulating fabric as a grid of points held together by constraints, so capes, flags and curtains move with gravity, wind and the character. Games limit the points and use simple collision shapes to stay within the frame budget.
**Usage:** "The cape clips through the legs, add capsule colliders for the cloth."
**Related:** position-based dynamics (PBD, XPBD), Verlet integration, soft body, collider (collision shape)
**Plain:** The game treats cloth as a net of connected points so that it swings and folds naturally.
**Simple:** A fishing net: pull one knot and the neighbors follow, and the whole thing drapes over what is under it.

### soft body
**Meaning:** An object that can squash and bend, simulated as connected points or small volume elements instead of one rigid piece. It costs far more than a rigid body, so games use it sparingly or fake it with animation or shaders.
**Usage:** "We can't afford a soft body for every slime, just do the wobble in the vertex shader."
**Related:** rigid body (rigidbody), cloth simulation, position-based dynamics (PBD, XPBD)
**Plain:** A squishy object in a game, such as jelly or a tire, that changes shape when hit.
**Simple:** Poke a water balloon and it dents and wobbles, while a stone only rolls.

### fluid simulation (particles, grids)
**Meaning:** Approximating the motion of water, smoke or fire with many particles, a grid of cells or both. Games trade accuracy for speed and often run it on the GPU or replace it with height waves and animated textures.
**Usage:** "The smoke grid is too coarse, but doubling the resolution won't fit in the frame budget."
**Related:** compute shader (GPU compute), buoyancy, soft body
**Plain:** The game imitates flowing water or smoke by tracking many tiny bits or small boxes of space. It only needs to look right.
**Simple:** Pouring a bag of marbles imitates flowing water: each one is simple, but together they stream and pile up.

### destruction system (fracture)
**Meaning:** An engine feature that swaps an intact object for pieces, usually cut beforehand in a tool, and simulates them as rigid bodies when it takes enough damage. Debris is often removed or frozen after a while to save performance.
**Usage:** "The wall shatters into too many chunks, lower the fracture level for the Switch build."
**Related:** rigid body (rigidbody), convex hull (convex decomposition), sleeping bodies (physics sleep, islands)
**Plain:** The system that lets walls and objects break apart. The pieces are usually prepared in advance and simply let loose when hit.
**Simple:** A jigsaw puzzle that looks like one picture until you bump the table and the pieces scatter.

### vehicle physics (raycast vehicle)
**Meaning:** A vehicle model where the chassis is one rigid body and each wheel is a ray or shape cast downward. The measured distance drives a spring and damper, and tire grip is calculated as forces at the contact point.
**Usage:** "With a raycast vehicle the wheels are just visuals, so curbs need a shape cast to feel right."
**Related:** raycast, center of mass, physics substepping, rigid body (rigidbody)
**Plain:** A trick for driving games: the car is one solid box held up by invisible springs where the wheels appear to be.
**Simple:** Four pogo sticks under a box, each pushing up more the closer the box gets to the ground.

### buoyancy
**Meaning:** In an engine, an upward force applied to bodies inside a water volume, based on how much of them is submerged. Sampling several points on a hull lets a boat pitch and roll with the waves, and added drag stops endless bobbing.
**Usage:** "The raft needs buoyancy points at all four corners or it won't tilt."
**Related:** trigger volume (sensor, overlap area), center of mass, fluid simulation (particles, grids)
**Plain:** The push that makes things float. The game adds it to objects that are in water.
**Simple:** Push a beach ball under the surface and it shoves back up. The deeper more of it goes, the harder it pushes.

### deterministic physics
**Meaning:** A simulation that produces identical results from identical starting state and inputs. Lockstep multiplayer and input-based replays depend on it, and it requires a fixed time step, a stable processing order and care with floating point differences between platforms.
**Usage:** "The replay drifts after a minute, something in our physics isn't deterministic."
**Related:** physics tick (fixed update, physics process), solver iterations, semi-implicit Euler integration (symplectic Euler)
**Plain:** Run the same situation twice and everything falls exactly the same way. Some online games and replays only work with that.
**Simple:** A music box plays the exact same tune every time you wind it, note for note.

### physics debug draw (collider view)
**Meaning:** An overlay that draws collision shapes, contact points, joints, rays and sleeping state as lines over the game. It shows what the physics actually sees, which often differs from the visible models.
**Usage:** "Turn on the collider view, I think there's an invisible box blocking that doorway."
**Related:** collider (collision shape), contact manifold, raycast, collision layers and masks (collision filtering, collision matrix)
**Plain:** A developer view that makes the hidden collision shapes visible, to find out why something bumps into thin air.
**Simple:** Like switching on the lights behind a stage set to see the supports the audience never sees.

### scene queries on the physics world
**Meaning:** Read-only questions to the physics world, such as raycasts, sweeps and overlap tests. Because they change nothing, many engines can run them in batches on several threads, as long as the world is not being modified at the same time.
**Usage:** "Batch the AI line of sight checks as scene queries on the job system, after the simulation step."
**Related:** raycast, shape cast (sweep test, sphere cast), overlap query, bounding volume hierarchy (BVH)
**Plain:** Ways for game code to ask what is where without moving anything. Several can often be asked at once.
**Simple:** Many people can read the same wall map at the same time, as long as nobody is redrawing it.

### PhysX (NVIDIA PhysX)
**Meaning:** NVIDIA's physics SDK, released as open source and used inside engines and custom games for rigid bodies, joints, scene queries and vehicles. It runs on the CPU, and some features can run on supported NVIDIA GPUs. Unity's built-in 3D physics is based on it.
**Usage:** "Unity's 3D rigidbodies run on PhysX, that's why the joint settings look so familiar."
**Related:** Havok (Havok Physics), Jolt Physics (Jolt), Chaos Physics (Unreal Chaos), rigid body (rigidbody)
**Plain:** A ready-made physics engine from the graphics card maker NVIDIA that many games use so they don't have to write their own.
**Simple:** Instead of building your own car engine, you buy a proven one and build the car around it.

### Havok (Havok Physics)
**Meaning:** A commercial physics middleware owned by Microsoft that studios license and integrate into their engines, known for stable, performant rigid body simulation in large games.
**Usage:** "The studio licensed Havok instead of maintaining its own solver."
**Related:** PhysX (NVIDIA PhysX), Jolt Physics (Jolt), Bullet (Bullet Physics)
**Plain:** A paid physics package that game makers plug into their games to handle falling, bumping and breaking.
**Simple:** A film studio hires a specialist stunt team rather than teaching its own actors to crash cars.

### Jolt Physics (Jolt)
**Meaning:** An open-source C++ rigid body physics library designed to use many CPU cores and to allow queries and background loading alongside the simulation. Godot ships it as a selectable 3D physics engine.
**Usage:** "Switch the project to Jolt and see if the stacks stop wobbling."
**Related:** PhysX (NVIDIA PhysX), Bullet (Bullet Physics), simulation island, Godot servers (RenderingServer, PhysicsServer)
**Plain:** A free physics engine that spreads its work over several processor cores. Godot users can choose it for 3D games.
**Simple:** A moving crew where several people carry boxes at once, without getting in each other's way.

### Bullet (Bullet Physics)
**Meaning:** A long-standing open-source C++ library for collision detection and rigid and soft body simulation, used in games, visual effects and robotics research, often through its Python binding PyBullet.
**Usage:** "Our old engine still ships Bullet, so the vehicle code is built on its raycast vehicle."
**Related:** PhysX (NVIDIA PhysX), Jolt Physics (Jolt), soft body, vehicle physics (raycast vehicle)
**Plain:** A free physics toolkit that programmers add to their own games or simulations.
**Simple:** A well-used toolbox handed around for years: game makers, film artists and robot builders all reach into it.

### Box2D
**Meaning:** An open-source 2D rigid body library with shapes, joints, continuous collision and queries. It works in its own units, recommended to be near meters, so games convert between pixels and world units at the boundary.
**Usage:** "Don't feed pixel sizes straight into Box2D, a 64 unit crate behaves like a building."
**Related:** rigid body (rigidbody), continuous collision detection (CCD), physics joint (hinge, slider, ball joint)
**Plain:** A small free physics engine for flat, two-dimensional games, where things stack, swing and topple.
**Simple:** Cardboard shapes sliding and stacking on a tabletop, with pins to make some of them swing.

### Chaos Physics (Unreal Chaos)
**Meaning:** Unreal Engine's built-in physics system, covering rigid bodies, destruction, cloth and vehicles. It replaced PhysX as the default in Unreal Engine 5.
**Usage:** "After the move to UE5 our ragdolls behave differently, Chaos needs new settings."
**Related:** Unreal Engine (UE5, UE), destruction system (fracture), PhysX (NVIDIA PhysX), cloth simulation
**Plain:** The part of Unreal Engine that makes things collide, fall and break apart.
**Simple:** It is the special effects crew built into the studio: when a wall must crumble, no outside firm is needed.

### Rapier (Rust physics engine)
**Meaning:** An open-source 2D and 3D physics library written in Rust, with optional deterministic results across platforms and bindings for JavaScript. Bevy games commonly use it through a plugin.
**Usage:** "Add the Rapier plugin to the Bevy project and give the ball a collider."
**Related:** Bevy, Rust in game engines, deterministic physics, Box2D
**Plain:** A free physics engine written in the Rust programming language, for flat and 3D games.
**Simple:** A ready-made set of rules for bouncing and stacking that you drop into a game written in Rust.
