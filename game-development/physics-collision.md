### rigid body
**Meaning:** A solid object that maintains its shape and mass distribution; simulated via integration of forces and torques without deformation.
**Usage:** "The rigid body receives impulse from the explosion; it flies outward with the correct mass."
**Related:** mass, inertia tensor, force integration, collision
**Plain:** A solid object in a physics simulation that never bends or squashes. Forces and twisting forces move and spin it, and its mass spread stays fixed.
**Simple:** A wooden crate hit by a blast flies away and tumbles, but it never dents or stretches.

### collision layer / mask
**Meaning:** Bits that determine which objects can collide with which; a body's mask must intersect with another's layer for a contact to be generated.
**Usage:** "The player capsule uses layer 1; the environment uses layer 2; masks prevent player clipping through walls."
**Related:** bitmask, collision filtering, collision group, layer assignment
**Plain:** Each object has a layer (what it is) and a mask (what it can hit). Two objects only touch when one's mask includes the other's layer.
**Simple:** Ghosts pass through other ghosts but bump into walls, because their settings say walls count and ghosts don't.

### CCD (Continuous Collision Detection)
**Meaning:** A technique to prevent tunneling by tracing continuous paths between frames for fast-moving objects; sweeps the shape along the trajectory.
**Usage:** "CCD stops the bullet from tunneling through the thin wall at high velocity."
**Related:** ray-shape sweep, tunneling prevention, substepping, impact time
**Plain:** For fast-moving objects, the game checks the whole path between frames, sliding the object's shape along it, so it can't skip through thin walls.
**Simple:** A fast ball is checked along its entire flight, so it stops at the net instead of popping out the other side.

### sweeps / raycasts
**Meaning:** Querying the physics world for the first collision along a ray or with a swept shape from a start to end point.
**Usage:** "Sweep the grenade's path; if it hits a player, register damage at the impact point."
**Related:** hit point, normal, fraction, collision filter
**Plain:** Asking the physics world what is hit first along a straight line (raycast) or by a shape moved from a start point to an end point (sweep).
**Simple:** You shine a laser pointer down a hallway and see exactly which door it lands on first.

### joints (articulation)
**Meaning:** Constraints that connect two bodies and restrict their relative motion (hinge, ball-and-socket, slider).
**Usage:** "The hinge joint connects the door to its frame; the torque motor opens it at 90 degrees per second."
**Related:** constraint, degrees of freedom, limit, motor
**Plain:** Links that connect two bodies and limit how they can move relative to each other, such as a hinge, a ball-and-socket or a slider.
**Simple:** A door swings on its hinges but can't slide or float away from the frame.

### cloth / soft body
**Meaning:** A deformable simulation that responds to forces, collisions, and internal pressure; often vertex-based or particle-based.
**Usage:** "Cloth simulation follows the character's skeleton; the wind force affects the cloth velocity."
**Related:** particle chain, self-collision, collision mesh, pressure
**Plain:** A physics simulation of things that bend and stretch, reacting to forces, collisions and inner pressure. It is often built from many connected points.
**Simple:** A cape flaps behind a running hero and drapes over their shoulders when they stop.

### physics timestep
**Meaning:** The fixed time interval (e.g. 1/60s) at which the physics engine integrates forces and updates body states.
**Usage:** "Fixed timestep at 60Hz ensures deterministic behavior across frame rate variance."
**Related:** substep, accumulator, variable timestep, determinism
**Plain:** The fixed length of time the physics engine moves forward in each update, applying forces and updating every object's motion.
**Simple:** Like a metronome ticking steadily, the physics updates at the same beat no matter how fast the screen redraws.

### tunneling
**Meaning:** A penetration error where a fast-moving object passes completely through a thin collider between physics frames without registering a collision.
**Usage:** "The high-velocity bullet tunnels through the glass; we enable CCD or increase substeps."
**Related:** CCD, sweep tests, substepping, collision margin
**Plain:** A fast object moves so far between physics updates that it ends up on the far side of a thin wall without any collision being noticed.
**Simple:** A bullet fired at a pane of glass appears on the other side, with the glass untouched.

### collision margin
**Meaning:** A distance buffer around colliders that prevents tiny penetration errors from causing continuous collision detection triggers.
**Usage:** "A 0.1f collision margin prevents the character from jittering when standing on thin geometry."
**Related:** penetration depth, jitter prevention, collider offset, skin width
**Plain:** A thin buffer zone around a collision shape that keeps tiny overlaps from setting off constant collision reactions.
**Simple:** A character stands on a thin plank without shaking, because a thin cushion around it absorbs tiny overlaps.

### broadphase
**Meaning:** The first stage of the collision detection system that quickly rejects pairs of objects that cannot possibly collide based on bounding volumes.
**Usage:** "The broadphase uses AABBs to cull 90% of object pairs before the narrowphase runs."
**Related:** bounding volume, SAP, grid, narrowphase
**Plain:** The first, quick step of collision checking. Using simple boxes around objects, it throws out pairs that can't possibly be touching.
**Simple:** Before checking who's holding hands, you first ignore anyone standing across the room from each other.

### narrowphase
**Meaning:** The second stage of collision detection that determines exact contact points between two colliders that passed the broadphase.
**Usage:** "The narrowphase GJK-EPA algorithm finds the penetration depth and contact normal between two convex shapes."
**Related:** GJK, EPA, penetration depth, convex hull
**Plain:** The second step of collision checking. For pairs that passed the quick first check, it finds exactly where and how deeply they touch.
**Simple:** Two people stand close; now you look carefully to see whether their hands actually touch and where.

### impulse / impulse resolution
**Meaning:** A sudden change in momentum applied during a collision; computed from the collision impulse and body mass.
**Usage:** "The impulse from the collision changes the player's velocity; the resulting motion feels responsive."
**Related:** momentum change, collision force, mass, velocity update
**Plain:** A sudden push applied during a collision that changes an object's speed and direction at once. How much it changes depends on the object's mass.
**Simple:** A pool ball smacks another, and the second one shoots away instantly; a heavier ball would barely budge.

### friction model
**Meaning:** A model that determines how much tangential velocity is preserved during a collision; commonly Coulomb friction or restitution.
**Usage:** "We use a friction coefficient of 0.6 for the player capsule; sliding feels natural without excessive slowing."
**Related:** Coulomb friction, restitution, contact tangent, surface friction
**Plain:** The rule a physics engine uses to decide how much sideways sliding speed an object keeps when surfaces touch. A common choice is Coulomb friction.
**Simple:** A hockey puck glides far on ice but stops quickly on carpet, because each surface follows its own grip rule.

### restitution
**Meaning:** The ratio of relative velocity after/before collision along the surface normal; determines how "bouncy" a collision is.
**Usage:** "A restitution of 0.5 makes the ball bounce half as high as it fell; the coefficient controls energy retention."
**Related:** coefficient of restitution, bounce, energy loss, contact normal
**Plain:** A number that says how bouncy a collision is: how fast two objects separate afterward compared with how fast they came together, measured straight into the surface.
**Simple:** A rubber ball bounces back high, while a lump of clay hits the floor and just stops.

### contact offset
**Meaning:** A small distance added to the collision detection to prevent self-collisions and resolve penetrations deterministically.
**Usage:** "A contact offset of 0.01f prevents the character from self-intersecting when crouching in tight spaces."
**Related:** penetration resolution, skin width, jitter prevention, collision margin
**Plain:** A small extra distance added to collision checking, so contacts are noticed slightly early and overlaps are sorted out in a consistent way.
**Simple:** A character crouches in a tight vent, and a thin invisible gap keeps their limbs from sinking into the walls.

### collision group
**Meaning:** A named group that organizes colliders; only colliders in interacting groups generate contacts.
**Usage:** "We put the player and enemies in group 'interact'; bullets and scenery are in group 'ignore'."
**Related:** layer mask, bitmask, group filtering, collision matrix
**Plain:** A named group for objects' collision shapes (the invisible outlines that can touch). Only objects in groups set to interact with each other bump; the rest pass through.
**Simple:** Players and enemies share a group that bumps into each other, while bullets sit in a group that passes straight through the player's group.

### character controller
**Meaning:** A specialized collision system for player characters that handles standing, walking, sliding, and slope following.
**Usage:** "The character controller slides along walls rather than stopping abruptly; the collision offset prevents floor jitter."
**Related:** capsule collider, up vector, slide along normal, step offset
**Plain:** A special collision setup for player characters that handles standing, walking, sliding along walls and following slopes.
**Simple:** Your hero walks up a hill and slides along a wall instead of stopping dead when bumping into it.

### ragdoll
**Meaning:** A simulation of a skeleton's physics after a character becomes ragdoll-enabled; typically involves disabling the character controller and simulating all joints.
**Usage:** "On death, we switch from the character controller to the ragdoll simulation; all bones simulate physically."
**Related:** physics simulation, joint constraints, inertia tensor, mass distribution
**Plain:** When enabled, the character's skeleton is handed to physics: normal movement control is switched off and every joint swings freely under forces.
**Simple:** A defeated character goes limp and tumbles down the stairs, arms and legs flopping naturally.

### kinematic body
**Meaning:** A body that can be moved by code but participates in collision detection without being affected by forces or mass.
**Usage:** "The moving platform is a kinematic body; it slides the player along with it when stood upon."
**Related:** static body, dynamic body, character controller, mass properties
**Plain:** An object moved directly by code that still takes part in collisions but is not pushed around by forces or other objects.
**Simple:** A moving platform glides back and forth on its path, carrying the player, and no crate can knock it off course.

### static body
**Meaning:** A body that does not move and does not have mass; used for level geometry and scenery that never changes.
**Usage:** "The level walls are static bodies; they never move even when the player pushes against them."
**Related:** kinematic body, dynamic body, world geometry, level design
**Plain:** An object that never moves and has no mass, used for level walls, floors and scenery that stay put.
**Simple:** The player shoves a castle wall with all their might, and it doesn't budge an inch.

### dynamic body
**Meaning:** A body that has mass and is affected by forces, gravity, and collision reactions; the main type for moving objects.
**Usage:** "The rigid body is a dynamic sphere; gravity pulls it down and it bounces on collision."
**Related:** mass, forces, rigid body, kinematic body
**Plain:** An object with mass that gravity, forces and collisions all move. It is the usual type for things that move around.
**Simple:** A ball drops from a shelf, bounces on the floor and rolls away.

### mass space / inverse mass
**Meaning:** The mass of a body stored as either mass or inverse-mass (1/m) for computational efficiency in impulse calculations.
**Usage:** "We store inverse mass to avoid division by zero; a zero inverse mass means the body is infinite."
**Related:** mass, inverse mass, mass ratio, impulse scalar
**Plain:** Storing an object's mass as one divided by its mass makes collision math quicker, and a value of zero can stand for an object too heavy to move.
**Simple:** Each crate's tag says how easily it moves, not how heavy it is; a tag reading zero means it never moves.

### impulse scalar
**Meaning:** The magnitude of the collision impulse divided by the sum of inverse masses; determines the velocity change per body.
**Usage:** "The impulse scalar is 2.5; the first body gains 1.5 velocity and the second gains 1.0."
**Related:** impulse, inverse mass, velocity change, collision severity
**Plain:** A single number for how strong the collision push is, worked out using both bodies' masses. It sets how much each body's speed changes.
**Simple:** Two bumper cars collide; one strength number decides how fast each one bounces away, and the lighter car moves more.

### penetration depth
**Meaning:** The amount by which two colliders overlap along the contact normal; used to resolve the collision.
**Usage:** "A penetration depth of 0.02f requires a corrective impulse to push the bodies apart."
**Related:** contact offset, resolution, corrective impulse, penetration normal
**Plain:** How far two colliding shapes overlap, measured along the push direction. The engine uses it to separate them.
**Simple:** Two snowballs squash into each other a little, and you measure how far one sank into the other to pull them apart.

### contact normal
**Meaning:** The unit vector perpendicular to the collision surface at the contact point; determines the direction of the impulse.
**Usage:** "The contact normal points upward; the impulse pushes the object away from the surface."
**Related:** penetration depth, impulse direction, surface normal, collision manifold
**Plain:** A direction pointing straight out from the touched surface at the contact point. The collision push follows this direction.
**Simple:** A ball lands on a tilted roof and gets pushed straight out from the roof's surface, not straight up.

### friction coefficient
**Meaning:** A value (typically 0-1) that determines how much tangential velocity is preserved during sliding contact.
**Usage:** "A friction coefficient of 0.8 makes the player slow down quickly when moving on a slope; low values slide further."
**Related:** friction model, Coulomb friction, tangent direction, surface slip
**Plain:** A number, often between 0 and 1, that sets how strongly surfaces grip during sliding. Higher values slow sliding objects faster; lower values let them slide farther.
**Simple:** Rubber boots stop quickly on pavement, but socks slide a long way across a polished floor.

### collision callback
**Meaning:** A user-provided function that is called when two colliders begin or end overlapping; used for gameplay events.
**Usage:** "The OnCollisionEnter callback spawns particle effects at the contact point; the designer adds sound and VFX."
**Related:** event system, begin overlap, end overlap, contact point
**Plain:** A function the programmer provides that the physics engine calls when two colliders start or stop overlapping, used to trigger game events.
**Simple:** When a ball hits the bell, a little piece of code runs and makes it ring.

### trigger volume
**Meaning:** A collider that detects overlaps but does not produce physical collision response; used for volumes like triggers, volumes, or zones.
**Usage:** "The trigger volume at the checkpoint; when the player enters, the game saves the progress."
**Related:** overlap detection, non-physical, event zone, volume activator
**Plain:** An invisible area that detects when something enters or leaves it but doesn't block or push anything.
**Simple:** Walk through an invisible doorway near the flag and the game saves your progress, without you feeling anything.

### physics solver iteration
**Meaning:** The number of iterations the physics engine runs to solve contact constraints; more iterations increase accuracy but cost more CPU.
**Usage:** "We increased the solver iteration count to 10; the stack of boxes now stabilizes without jitter."
**Related:** constraint solver, iteration count, stability, performance trade-off
**Plain:** How many times the physics engine repeats its pass to fix contacts each step. More passes give more accurate results but use more processor time.
**Simple:** A stack of boxes wobbles; checking and nudging them more times each moment makes them sit still, but takes longer.

### split impulse
**Meaning:** A technique that separates the tangential and normal impulse calculations to prevent friction from affecting penetration resolution.
**Usage:** "Split impulse ensures that friction doesn't push the object out of the surface during fast sliding."
**Related:** normal impulse, tangential impulse, friction, penetration resolution
**Plain:** A method that handles pushing overlapping objects apart separately from the regular collision push, so one doesn't disturb the other.
**Simple:** A box sliding fast across a floor stays on the floor instead of being flung upward while it's nudged out of overlap.

### warmstarting
**Meaning:** Reusing previous frame's constraint impulses as initial guesses for the current frame's solver; improves performance and stability.
**Usage:** "Warmstarting the solver from the previous frame's impulses; the stack of boxes is more stable."
**Related:** solver performance, constraint solver, history, stability
**Plain:** The physics solver starts each step from the pushes it found in the previous step, instead of from zero, which makes it faster and steadier.
**Simple:** You redo a jigsaw starting from last time's nearly finished picture, so it is done in a few moves instead of from scratch.

### max contacts
**Meaning:** The maximum number of contact points to generate for a single collider pair; prevents infinite loops on complex shapes.
**Usage:** "Max contacts set to 4; complex polyhedra generate up to 4 contact points per pair."
**Related:** contact manifold, complex shapes, collision detection, performance
**Plain:** A cap on how many touching points the engine records for one pair of colliders, so complex shapes don't produce endless contact points.
**Simple:** Even if a jagged rock touches the ground in many places, the game keeps only a few touching spots and ignores the rest.

### collision filter data
**Meaning:** Data that determines whether two colliders should interact; includes mask bits and group indices.
**Usage:** "The filter data mask=1 and group=0 ensures the player only collides with environment, not UI elements."
**Related:** mask, group, category, collision matrix
**Plain:** Settings stored on each collider, such as bit flags and group numbers, that decide whether two colliders should interact.
**Simple:** Each object carries a badge listing what it can bump into, so the player hits walls but passes through menu buttons.

### convex hull
**Meaning:** The simplest convex shape that encloses a set of points; used as collider geometry for complex objects.
**Usage:** "We compute the convex hull of the enemy model; the narrowphase uses it for GJK collision tests."
**Related:** convex shape, point set, GJK, EPA
**Plain:** The simplest bulge-free shape that wraps around a set of points. It is used as a simpler collision shape for detailed objects.
**Simple:** Stretch a rubber band around a handful of pins and it snaps into the tightest outline with no dents.

### concav collision mesh
**Meaning:** A concave collider constructed from multiple convex shapes (e.g., hierarchy of boxes or spheres).
**Usage:** "The concav collision mesh uses a hierarchy of 15 convex hulls; it closely follows the visual geometry without being too expensive."
**Related:** convex hull, convex decomposition, visual mesh, collision performance
**Plain:** A collision shape with dents or hollows, built by combining several simple bulge-free shapes, such as boxes or spheres.
**Simple:** A bowl's shape is built from several small blocks stuck together, so a marble can roll around inside it.

### collision pair
**Meaning:** A pair of colliders currently being evaluated for contact during the physics step.
**Usage:** "The broadphase produces a list of potential collision pairs; the narrowphase validates each one."
**Related:** broadphase output, narrowphase input, contact generation, contact manifold
**Plain:** Two colliders that the physics step is currently checking to see if they touch.
**Simple:** The referee lists every two players standing close, then checks each duo for a foul.

### collision manifold
**Meaning:** The data structure that stores all contact points, normals, and penetration depths for a collider pair.
**Usage:** "The collision manifold contains 2 contact points; the solver applies impulses at both points to resolve the collision."
**Related:** contact points, normals, penetration depths, solver
**Plain:** A record of everything about how two colliders touch: all contact points, the push direction and how deep they overlap.
**Simple:** A box resting on a table is touching at two corners, and the note lists both spots and how deep they sink.

### collision event
**Meaning:** An event fired when two colliders begin or cease overlapping; can carry contact data such as point, normal, and depth.
**Usage:** "The collision event provides the contact point and normal; the gameplay code applies damage or sound effects."
**Related:** begin overlap, end overlap, contact data, gameplay trigger
**Plain:** A signal fired when two colliders start or stop overlapping. It can include contact details like the point, direction and depth.
**Simple:** A sword hits a shield, and the game gets a message saying where they met, then plays a clang.

### physics debug drawer
**Meaning:** A visualizer that draws debug lines and shapes representing colliders, contacts, and forces in the scene view.
**Usage:** "The debug drawer draws the collision shapes; we can see where the player is clipping through the floor."
**Related:** debug drawing, contact points, forces, scene view
**Plain:** A tool that draws lines and outlines in the scene to show collision shapes, contact points and forces, so developers can see what the physics is doing.
**Simple:** Turn on outline view and see the hero's foot outline sinking into the floor's outline, showing exactly where they clip.

### physics prediction
**Meaning:** Extrapolating the future position of a moving collider based on its current velocity and acceleration; used for prediction and targeting.
**Usage:** "Physics prediction estimates the player's position 0.5s ahead; the AI aims at the predicted position."
**Related:** velocity extrapolation, acceleration, aim prediction, leading shot
**Plain:** A game guesses where a moving object will be soon by extending its current speed and how that speed is changing. Enemies can then aim at that future spot instead of where the object is now.
**Simple:** A goalkeeper sees the ball flying left and dives toward where it will arrive, not where it is right now.

### broadphase AABB
**Meaning:** An axis-aligned bounding box used as the primitive for the broadphase culling stage.
**Usage:** "Each dynamic body has an AABB that expands when the object rotates; the broadphase culls static geometry first."
**Related:** AABB, bounding volume, SAP, grid
**Plain:** A box lined up with the world's axes is drawn around each object. A quick first check compares these simple boxes to rule out objects that cannot be touching before any detailed test.
**Simple:** Before checking if two toys really touch, you first see whether their shoe boxes overlap. If the boxes are apart, the toys are too.

### SAP (Sweep and Prune)
**Meaning:** A sweep-and-prune broadphase algorithm that sorts axes independently to efficiently detect overlapping AABBs.
**Usage:** "SAP on the three sorted axes; we remove overlapping pairs before the narrowphase runs."
**Related:** broadphase, AABB, sorted axes, pair removal
**Plain:** Sweep and prune is a quick first check that sorts the start and end of every object's bounding box along each axis separately. Only objects whose ranges overlap on every axis are kept as possible collisions.
**Simple:** Runners on a track are listed by start and finish positions. Only runners whose stretches overlap on the list could possibly bump into each other.

### grid broadphase
**Meaning:** A spatial partitioning broadphase that divides the world into cells; only objects in the same or adjacent cells are tested.
**Usage:** "Grid broadphase with 10m cells; the scene has 500 objects and each cell has ~5 on average."
**Related:** broadphase, spatial partitioning, cell size, adjacent cells
**Plain:** The game world is split into cells like a grid. Collision checks only compare objects in the same cell or neighbouring cells, skipping everything far away.
**Simple:** A school checks for students passing notes only between desks in the same row block or the block next door, never across the whole hall.

### dbvt (DynamicBoundingVolumeTree)
**Meaning:** A dynamic bounding volume tree that reorganizes as objects move; efficient for scenes with many moving objects.
**Usage:** "DBVT rebalances when objects move more than 0.5m per frame; the broadphase remains efficient during animation."
**Related:** broadphase, bounding volume tree, dynamic, rebalance
**Plain:** A tree of nested boxes groups nearby objects so collision checks can skip whole groups at once. The tree reorganises itself as objects move, which suits scenes full of moving things.
**Simple:** Toys sit in boxes inside bigger boxes. When a toy rolls across the room, you move it into the box nearest its new spot.

### velocity iteration
**Meaning:** The number of iterations the velocity solver runs during each physics step; affects how quickly constraints settle.
**Usage:** "Velocity iteration count of 8; the character's joints settle quickly without bouncing."
**Related:** solver iteration, constraint solver, stability, performance
**Plain:** The number of times, per physics step, the engine repeats its pass that corrects speeds so connected parts and contacts agree. More passes let joints and stacks settle faster, at extra cost.
**Simple:** Untangling a necklace by giving it several gentle shakes each second; more shakes and it hangs straight sooner.

### position iteration
**Meaning:** The number of iterations the position solver runs during each physics step; affects how accurately positions are constrained.
**Usage:** "Position iteration count of 4; the characters' feet stay planted on the ground during movement."
**Related:** solver iteration, constraint solver, accuracy, performance
**Plain:** The number of times, per physics step, the engine repeats its pass that nudges objects' positions back into allowed places. More passes keep things more accurately in place, such as feet resting on the floor.
**Simple:** You straighten a picture frame, step back, then straighten it again. A few extra tries and it hangs exactly level.

### max velocity
**Meaning:** The maximum linear velocity a dynamic body can reach; prevents runaway speeds from accumulating forces.
**Usage:** "Max velocity 10m/s; the player character caps at running speed even with continuous acceleration."
**Related:** force accumulation, drag, terminal velocity, movement clamping
**Plain:** A cap on how fast a moving object may travel in a straight line. Even if forces keep pushing, its speed stops growing at this limit, preventing runaway speeds.
**Simple:** A toy car keeps being pushed downhill, but a built-in limit stops it from ever going faster than one fixed top speed.

### max angular velocity
**Meaning:** The maximum angular velocity a dynamic body can reach; prevents objects from spinning out of control.
**Usage:** "Max angular velocity 5rad/s; the ragdoll's spinning is capped to prevent unrealistic flailing."
**Related:** angular velocity, torque, damping, simulation stability
**Plain:** A cap on how fast a moving object may spin. However much turning force builds up, its rotation speed stays at or below this limit, so it cannot spin out of control.
**Simple:** A fidget spinner that you keep flicking but which never spins faster than a set speed, however hard you flick.

### sleep threshold
**Meaning:** A speed threshold below which a dynamic body is put to sleep (deactivated) to save CPU cycles.
**Usage:** "Sleep threshold 0.1m/s; the object automatically sleeps when it comes to rest and wakes when touched."
**Related:** energy, deactivation, activation, stability
**Plain:** The speed below which a moving object is switched off (put to sleep) by the physics engine. Sleeping objects stop being simulated, which saves processing until something disturbs them.
**Simple:** A ball rolls slower and slower until it is barely moving. At that point the game stops watching it until someone kicks it.

### wake up / sleep
**Meaning:** A dynamic body can be put to sleep (deactivated) when it's at rest, and woken up when disturbed.
**Usage:** "The box sleeps when its speed falls below the threshold; the player pushing it wakes it up."
**Related:** sleep threshold, energy, deactivation, activation
**Plain:** An object at rest can be put to sleep, meaning the physics engine stops updating it. When something hits or pushes it, the object wakes up and is simulated again.
**Simple:** A crate sits still in a corner and the game ignores it. The player bumps it, and suddenly it slides and tumbles again.

### force accumulation
**Meaning:** Forces (gravity, player input, etc.) are accumulated each frame and applied as impulses during the physics step.
**Usage:** "Force accumulation adds gravity each frame; the resulting impulse moves the character downwards."
**Related:** forces, per-step integration, impulse application, gravity
**Plain:** During each frame, every force acting on an object, such as gravity or player input, is added up. The total is then applied together in the physics step to change the object's motion.
**Simple:** Gravity tugs down, the joystick pushes forward, wind pushes right. All three pushes are added up, and the character moves once using the total.

### torque accumulation
**Meaning:** Torques (rotational forces) are accumulated each frame and applied during the physics step to affect angular velocity.
**Usage:** "Torque accumulation applies the turning input each frame; the character yaws smoothly."
**Related:** rotational force, angular acceleration, turn input, yaw pitch roll
**Plain:** During each frame, every turning force on an object is added up. The total is applied in the physics step and changes how fast the object spins.
**Simple:** Two kids push the rim of a merry-go-round, both clockwise. Their pushes add together, and it spins up according to the total.

### damping
**Meaning:** A linear or angular damping factor that gradually reduces velocity; prevents infinite acceleration.
**Usage:** "Linear damping 0.1; the player slows down gradually when no input is given, without sudden stops."
**Related:** velocity reduction, friction, drag, stability
**Plain:** A setting that slowly reduces an object's speed or spin over time, like friction from the air. Without it, objects could keep moving or speeding up forever.
**Simple:** You stop pedalling a bike on flat ground and it gradually slows down instead of rolling on forever.

### collision skin width
**Meaning:** A small thickness added to colliders to resolve penetrations and avoid identical geometry intersections.
**Usage:** "Collision skin width 0.001f; prevents Z-fighting between adjacent floor tiles."
**Related:** penetration resolution, margin, jitter prevention, skin width
**Plain:** A thin extra margin added around collision shapes. It gives the engine room to separate objects that have sunk into each other and avoids problems when two surfaces line up exactly.
**Simple:** Two floor tiles sit edge to edge. A thin invisible margin around each keeps them from merging or sinking into each other.

### collision culling
**Meaning:** The process of removing collider pairs that cannot possibly collide based on spatial partitioning or distance checks.
**Usage:** "Broadphase culling removes 95% of pairs; only the remaining 5% enter the narrowphase."
**Related:** broadphase, narrowphase, spatial partitioning, distance check
**Plain:** Before doing exact collision checks, the engine throws out pairs of objects that cannot possibly touch, using distance or which area of the world they are in. Only the remaining pairs get checked carefully.
**Simple:** A teacher only checks for elbow bumps between kids sitting at the same table, not kids on opposite sides of the room.

### destruction (destructible objects)
**Meaning:** Objects that break apart in response to damage, swapping an intact mesh for pieces that simulate as rigid bodies, with rules for what breaks, when and how far.
**Usage:** "Destruction on the pillars is visual only; the AI navmesh doesn't know the cover is gone."
**Related:** fracture, debris, rigid body
**Plain:** Objects that break when damaged: the whole model is swapped for separate pieces that fall and tumble on their own. Rules decide what can break, when, and how far the damage spreads.
**Simple:** A wooden fence takes a hit, vanishes, and is replaced by planks that topple and scatter across the grass.

### fracture (pre-fractured mesh)
**Meaning:** Splitting a mesh into pieces ahead of time, usually with Voronoi cells, clustered into a hierarchy so damage can release small or large chunks.
**Usage:** "Fracture the wall into 40 pieces in two clusters; 300 pieces tanks the physics when it all breaks."
**Related:** destruction, debris, convex hull
**Plain:** A 3D model is cut into pieces in advance, often into irregular cell shapes, and the pieces are grouped into larger chunks. Damage can then release small bits or whole chunks.
**Simple:** A chocolate bar scored into squares and rows: a light tap snaps off one square, a hard hit breaks off a whole row.

### debris (physics debris)
**Meaning:** Small simulated pieces left by destruction or impacts, kept within a budget by lifetimes, sleeping, merging and despawning out of view.
**Usage:** "Debris sleeps after two seconds and fades after ten, or the physics cost keeps rising through the fight."
**Related:** destruction, sleep threshold, effects cost
**Plain:** Small pieces left behind after something breaks or gets hit, simulated as physical objects. To keep the cost limited, they stop moving after a while, merge, or disappear when nobody is looking.
**Simple:** After a wall collapses, rubble tumbles around, settles, and quietly vanishes once the player walks away.

### vehicle physics
**Meaning:** Simulating vehicles from a rigid body chassis plus tyre, suspension, engine, gearbox and differential models, usually stepped faster than the main physics tick.
**Usage:** "The car rolls over on every kerb; stiffen the anti-roll bars and lower the centre of mass."
**Related:** rigid body, physics timestep, friction model, raycasts
**Plain:** A vehicle is simulated as a solid body plus models of its tyres, springs, engine, gears and the part splitting power between wheels. This simulation usually updates more often than the rest of the physics.
**Simple:** In a racing game, tyres grip the road, springs soak up bumps and the engine shifts gears, all recalculated many times each second.

### AABB (axis-aligned bounding box)
**Meaning:** A box whose edges are aligned to the world axes, stored as a min and max corner. Overlap tests are a few comparisons, so AABBs are used for broadphase collision, culling, picking and spatial structures, at the cost of a looser fit on rotated objects.
**Usage:** "Test the AABBs first and only run the expensive mesh check when they overlap."
**Related:** broadphase AABB, bounding volume hierarchy, collider, oriented bounding box
**Plain:** AABB (axis-aligned bounding box) is a simple box drawn around an object, always lined up straight with the world, used to check quickly if two things might touch.
**Simple:** Like checking whether two parcels' cardboard boxes touch before worrying about the oddly shaped gifts inside.

### collider (collision shape)
**Meaning:** The simplified geometry a physics engine uses for an object's collisions and queries, separate from its rendered mesh. Can be a primitive, convex hull or triangle mesh, and may act as a solid or a trigger.
**Usage:** "The collider is a capsule, so the character slides around the corner of the crate."
**Related:** primitive colliders, rigid body, trigger volume, collision layer / mask
**Plain:** An invisible, simple shape attached to a game object that the physics system uses to tell when it bumps into things.
**Simple:** Like an invisible bubble wrap around a toy that decides what it bumps into, whatever the toy looks like.

### gravity (gravity scale)
**Meaning:** A constant acceleration applied each physics step to dynamic bodies, usually about 9.81 m/s² downward in realistic scales. Games often tune it per object with a gravity scale, or raise it while falling for snappier jumps.
**Usage:** "Use a gravity scale of 2.5 on the way down so the jump doesn't feel floaty."
**Related:** rigid body, apex hang (gravity modulation), Gravity Vector, jump buffering
**Plain:** The constant pull that makes objects fall in a game. Designers often change its strength for each object so jumps and falls feel right.
**Simple:** Like adjusting how heavy a ball feels, so it floats like a balloon or drops like a stone.

### ground check (grounded check)
**Meaning:** A test, usually a short downward raycast, sphere cast or overlap, run each physics step to decide whether a character is standing on walkable ground. It gates jumping, landing, slope handling and animations.
**Usage:** "The ground check ray is too short, so the player can't jump while walking down slopes."
**Related:** raycasting, character controller, coyote time, sweeps / raycasts
**Plain:** A quick test a game runs to see if a character is standing on the floor, which decides whether they are allowed to jump.
**Simple:** Like tapping your foot down in the dark to check there's a step there before putting weight on it.

### hitbox and hurtbox
**Meaning:** Collision volumes used in combat: a hitbox is the region that deals damage, such as a sword swing, and a hurtbox is the region that can receive it, such as a character's body. A hit registers when a hitbox overlaps a hurtbox.
**Usage:** "The kick's hitbox stays active two frames after the animation ends, so it hits players behind you."
**Related:** hit detection (hit registration, hitreg), invincibility frames, collider, damage system
**Plain:** Invisible shapes in fighting and action games: one shows where an attack can hurt, the other shows where a character can be hurt. A hit counts when they touch.
**Simple:** Like a paint-covered glove and a white shirt: a hit counts only where the paint touches the shirt.

### hitscan (instant-hit weapon)
**Meaning:** A weapon or attack that resolves instantly by casting a ray from the muzzle or camera along the aim direction and hitting the first collider, instead of simulating a travelling projectile with speed and drop.
**Usage:** "The sniper is projectile-based, but the pistol stays hitscan for responsiveness."
**Related:** raycasting, hit detection (hit registration, hitreg), projectile, lag compensation (rewind hit detection)
**Plain:** A kind of game weapon where the shot hits whatever you are aiming at the instant you fire, with no flying bullet.
**Simple:** Like a laser pointer: press the button and the dot is already on the wall.

### primitive colliders (box, sphere, capsule collider)
**Meaning:** Collision shapes defined by a few numbers, such as boxes, spheres and capsules, whose contact tests are analytic and cheap. Preferred over mesh colliders for most dynamic objects; capsules are standard for characters.
**Usage:** "Swap the barrel's mesh collider for a capsule collider; it's far cheaper and rolls correctly."
**Related:** collider, AABB, mesh collider, character controller
**Plain:** Simple invisible shapes like boxes, balls and pill shapes used for collisions, because the computer can check them much faster than detailed ones.
**Simple:** Like wrapping a lumpy present in a plain box so it stacks easily.

### raycasting (raycast, line trace)
**Meaning:** Casting a ray from an origin in a direction, up to a maximum distance, into the physics or collision world and returning the first hit, with its point, normal, distance and collider. Used for shooting, line of sight, ground checks and mouse picking.
**Usage:** "Raycast from the camera through the mouse position to find which unit the player clicked."
**Related:** sweeps / raycasts, hitscan, ground check, collision layer / mask
**Plain:** Shooting an invisible straight line from a point in some direction to find the first thing it hits and exactly where.
**Simple:** Like shining a torch down a dark corridor to see the first thing the beam lands on.
