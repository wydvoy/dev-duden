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

### concave collision mesh
**Meaning:** A collision shape with dents or hollows. Physics engines usually allow a true concave triangle mesh only for static objects, so moving objects get an approximation made of several convex shapes.
**Usage:** "The bowl needs a concave collision mesh, so split it into 15 convex hulls or the marble will sit on an invisible lid."
**Related:** convex hull, convex decomposition, compound collider, mesh collider
**Plain:** A collision shape with dents or hollows. For moving objects it is usually built from several simple shapes without dents.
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

### bounding sphere
**Meaning:** A sphere that fully encloses an object, used for the cheapest culling and collision rejection tests. Sphere tests need only a distance comparison and are unaffected by rotation, but fit elongated shapes poorly.
**Usage:** "Do a bounding sphere check first; only run the mesh test if the spheres overlap."
**Related:** AABB (axis-aligned bounding box), OBB (oriented bounding box), broadphase, occlusion culling (visibility culling)
**Plain:** An invisible ball drawn around an object to quickly check whether it could be touching or visible, before doing slower exact checks.
**Simple:** Like checking if two people are within arm's reach before asking whether they are actually shaking hands.

### buoyancy (floating physics)
**Meaning:** Simulating the upward force on bodies in water, proportional to the volume submerged, usually by sampling points against the water surface each physics step. It is combined with water drag to make boats and debris float and bob.
**Usage:** "The boat uses eight buoyancy points sampled against the wave height, plus drag so it settles."
**Related:** rigid body, damping, vehicle physics
**Plain:** Making objects float in a game's water by pushing them up depending on how much of them is underwater.
**Simple:** Like a rubber duck in the bath: push it down and it pops back up.

### compound collider (multi-shape collider)
**Meaning:** A single rigid body whose collision is made of several primitive shapes such as boxes, spheres and capsules. It approximates complex or concave objects while keeping fast primitive collision tests.
**Usage:** "Make the chair a compound collider of five boxes instead of a mesh collider."
**Related:** primitive colliders (box, sphere, capsule collider), convex decomposition (V-HACD), rigid body
**Plain:** Building an object's invisible collision shape out of several simple shapes stuck together.
**Simple:** Like modelling a table out of one flat board and four sticks instead of carving it exactly.

### hinge joint (hinge constraint)
**Meaning:** A physics joint that lets two bodies rotate relative to each other around a single axis, optionally with angle limits, a motor or a spring. Doors, levers and wheels on simple vehicles use it.
**Usage:** "Put a hinge joint on the door with a 110-degree limit so it can't swing through the wall."
**Related:** joints (articulation), spring joint (spring constraint), ragdoll
**Plain:** A physics link that lets an object swing around one line, like a door on its hinges.
**Simple:** A gate that swings open and shut but can't lift off its posts.

### mesh collider (triangle mesh collider)
**Meaning:** A collider built directly from an arbitrary triangle mesh, giving exact collision against complex geometry. Concave mesh colliders are usually limited to static or kinematic bodies and cost more than primitive shapes.
**Usage:** "Use a mesh collider for the cave walls, but never on the moving rocks."
**Related:** collider (collision shape), convex hull, concave collision mesh, primitive colliders (box, sphere, capsule collider)
**Plain:** An invisible collision shape that exactly follows the surface of a detailed 3D model. It is precise but slow, so it is used mainly on things that don't move.
**Simple:** Like a mould pressed exactly around a statue, compared with just putting the statue in a box.

### OBB (oriented bounding box)
**Meaning:** A bounding box that rotates with the object, so it fits tighter than an axis-aligned box. OBB intersection tests are more expensive and usually use the separating axis theorem.
**Usage:** "The AABB of the rotated plank is huge; use an OBB for the hit test."
**Related:** AABB (axis-aligned bounding box), separating axis theorem (SAT), bounding sphere
**Plain:** An invisible box around an object that turns when the object turns, so it hugs the object more closely.
**Simple:** A shoebox tilted to match a tilted book, instead of a bigger upright box around it.

### overlap query (overlap test, overlap sphere)
**Meaning:** A physics query that returns all colliders inside a given volume, such as a sphere or box, at a single instant without moving anything. It is used for explosions, area attacks and proximity checks.
**Usage:** "On detonation do an overlap sphere with a 5 m radius and damage everything on the enemy layer."
**Related:** raycasting (raycast, line trace), trigger volume, collision layer / mask
**Plain:** Asking the game which objects are inside a certain area right now, such as everything within the blast of an explosion.
**Simple:** Like counting everyone standing inside a chalk circle at the moment the whistle blows.

### physics interpolation (rigidbody interpolation)
**Meaning:** Rendering a physics object's position blended between its last two fixed physics steps, so motion looks smooth when the frame rate does not match the physics rate. Extrapolation is the variant that predicts ahead instead.
**Usage:** "The camera jitters because the player isn't using rigidbody interpolation; turn it on."
**Related:** physics timestep, fixed timestep, interpolation
**Plain:** Smoothing how moving objects are drawn between physics updates, so they don't jerk when the screen updates faster than the physics.
**Simple:** Like a flipbook with extra in-between drawings so the movement looks smooth.

### physics material (surface friction and bounciness)
**Meaning:** An asset assigned to a collider that sets surface properties such as static and dynamic friction, restitution and how they combine with the other surface. It makes ice slippery and rubber bouncy.
**Usage:** "Give the ice a physics material with friction near zero so the crates slide."
**Related:** friction coefficient, restitution, collider (collision shape)
**Plain:** A setting on an object's surface that decides how slippery and how bouncy it is when things touch it.
**Simple:** A ball bounces high on a wooden floor and barely at all on a thick carpet.

### physics substepping (sub-stepping)
**Meaning:** Splitting one frame's physics update into several smaller time steps so fast motion, stiff joints and collisions stay stable when the frame time is long. It costs proportionally more CPU.
**Usage:** "Turn on substepping for the vehicle; at 30 FPS the suspension explodes otherwise."
**Related:** physics timestep, tunneling, CCD (Continuous Collision Detection)
**Plain:** Doing the physics math in several small steps per frame instead of one big jump, so fast or springy things behave properly.
**Simple:** Like crossing stepping stones one at a time instead of trying to leap the whole river.

### projectile physics (ballistics, bullet drop)
**Meaning:** Simulating projectiles as moving objects with velocity, gravity and often drag, checked for hits along their path each step, rather than as instant hits. It produces travel time and bullet drop that players must lead and compensate for.
**Usage:** "Snipers use projectile ballistics with bullet drop, while SMGs stay hitscan."
**Related:** hitscan (instant-hit weapon), raycasting (raycast, line trace), CCD (Continuous Collision Detection)
**Plain:** Making shots in a game fly through the air like real objects, taking time to arrive and falling slightly over distance.
**Simple:** Like throwing a ball to a running friend: you aim a bit ahead and a bit high.

### separating axis theorem (SAT)
**Meaning:** The theorem that two convex shapes do not intersect if some axis exists onto which their projections do not overlap. Collision tests check candidate axes such as face normals and edge cross products, and the smallest overlap gives the contact normal.
**Usage:** "Our box-box test uses SAT with 15 axes and returns the axis of least penetration."
**Related:** OBB (oriented bounding box), narrowphase, convex hull, penetration depth
**Plain:** A rule for checking whether two simple shapes touch: if you can find any direction where their shadows don't overlap, they aren't touching.
**Simple:** If you can slide a sheet of paper between two boxes without touching either, they aren't colliding.

### slope limit (max walkable slope)
**Meaning:** A character controller setting giving the steepest surface angle the character can walk up; steeper surfaces are treated as walls or make the character slide. It is compared against the angle of the ground contact normal.
**Usage:** "Raise the slope limit to 50 degrees; players keep getting stuck on the rocky path."
**Related:** character controller, slope handling, ground check (grounded check)
**Plain:** The steepest hill a game character is allowed to walk up. Anything steeper acts like a wall or makes them slide back.
**Simple:** Like a shopping trolley you can push up a gentle ramp but not a steep one.

### spring joint (spring constraint)
**Meaning:** A physics joint that pulls two bodies toward a target distance with a spring force and damping, rather than holding them rigidly. It is used for ropes, bouncy attachments and grappling hooks.
**Usage:** "Use a spring joint with high damping for the grapple so the player doesn't yo-yo."
**Related:** hinge joint (hinge constraint), joints (articulation), damping
**Plain:** A stretchy physics link between two objects that pulls them back together like a spring when they move apart.
**Simple:** Like a bungee cord: stretch it and it pulls back, bouncing a little before it settles.

### PhysX
**Meaning:** NVIDIA's open-source physics SDK for rigid bodies, collision queries, character controllers, vehicles and cloth. It was the built-in 3D physics in Unity and in Unreal Engine 4, before Unreal moved to Chaos.
**Usage:** "Unity's 3D physics is PhysX, so the solver iteration settings map straight to it."
**Related:** Havok (Havok Physics), rigid body, physics solver iteration
**Plain:** A widely used physics engine from a graphics card maker that makes objects in games fall, collide and bounce realistically.
**Simple:** Like a ready-made rulebook for gravity and collisions that game makers plug in.

### Havok (Havok Physics)
**Meaning:** Commercial physics middleware used in many AAA games for rigid bodies, collision and destruction, known for performance and stability. It is also available as a physics backend for Unity's entity component system.
**Usage:** "Switching the ECS scene to Havok Physics fixed the stacking jitter."
**Related:** PhysX, Box2D, rigid body
**Plain:** A paid physics engine used in many big games to make objects move, collide and break believably.
**Simple:** Like hiring a specialist stunt team instead of choreographing every fall yourself.

### Box2D
**Meaning:** An open-source 2D rigid-body physics library, originally C++ and rewritten in C for version 3, that handles shapes, joints, contacts and continuous collision. It underlies or inspired the 2D physics of many engines and frameworks.
**Usage:** "The 2D physics is Box2D under the hood, so keep objects between 0.1 and 10 meters."
**Related:** PhysX, rigid body, joints (articulation)
**Plain:** A free physics engine for flat, two-dimensional games that makes shapes fall, roll and bump into each other.
**Simple:** Like the rules that make birds tumble and blocks topple in a cartoon slingshot game.

### melee hit detection (weapon traces, active frames)
**Meaning:** Detecting hits from swords, fists and similar attacks by sweeping traces or shapes along the weapon during the attack's active frames, and tracking already-hit targets so each is hit only once per swing.
**Usage:** "Fast swings were missing; trace between last frame's blade position and this one instead of a single overlap."
**Related:** hitbox and hurtbox, hit detection (hit registration, hitreg), raycasting (raycast, line trace)
**Plain:** Working out whether a sword swing or punch in a game actually hit someone, by tracking the weapon's path during the attack.
**Simple:** Like checking where a painted brush touched the wall during a stroke, not just where it ended.

### collide and slide (move and slide)
**Meaning:** A character movement algorithm that moves until it hits a surface, then removes the motion into the surface and continues along it with the remaining distance, repeating a few times. It lets characters slide along walls instead of stopping dead.
**Usage:** "Run collide and slide for up to four iterations so the player glides along corners."
**Related:** character controller, depenetration (penetration recovery), slope handling
**Plain:** Moving a game character so that when it bumps into a wall at an angle, it slides along the wall instead of getting stuck.
**Simple:** Like brushing along a hallway wall with your shoulder when you walk into it at an angle.

### depenetration (penetration recovery)
**Meaning:** Pushing apart bodies or characters that already overlap, usually along the minimum translation direction. It is needed after spawning, teleporting or fast motion, and must be limited to avoid violent pops.
**Usage:** "The crate spawned inside the wall and depenetration launched it across the map; clamp the velocity."
**Related:** penetration depth, collide and slide (move and slide), split impulse
**Plain:** Pushing two objects apart when they have ended up stuck inside each other in a game.
**Simple:** Like separating two magnets that snapped together by sliding one the shortest way out.

### convex decomposition (V-HACD)
**Meaning:** Splitting a concave mesh into a set of convex hulls that together approximate its shape, so it can be used as a dynamic collider. V-HACD is a widely used open-source algorithm for this.
**Usage:** "Run convex decomposition on the bathtub so it can fall and still hold objects inside."
**Related:** convex hull, compound collider (multi-shape collider), mesh collider (triangle mesh collider)
**Plain:** Breaking a complicated shape with dents and hollows into several simpler bulging pieces, so the physics can handle it quickly.
**Simple:** Like building a cup shape out of several lumps of clay, none with a dent.

### simple vs complex collision (collision proxy)
**Meaning:** Keeping a cheap simplified collision shape, the proxy, for physics simulation and movement, while using the detailed render mesh only for precise queries like bullet impacts or decals.
**Usage:** "Characters walk on the simple collision, but the bullet trace uses complex so decals land right."
**Related:** mesh collider (triangle mesh collider), primitive colliders (box, sphere, capsule collider), compound collider (multi-shape collider)
**Plain:** Giving each object a rough invisible shape for everyday physics, and using its detailed shape only when precision really matters.
**Simple:** Like a crash-test dummy for driving tests, but the real person for the photo shoot.

### inertia tensor (moment of inertia)
**Meaning:** A 3x3 matrix describing how a rigid body's mass is distributed around its axes, which determines how strongly it resists rotation about each axis. Engines usually compute it from the colliders, but it can be overridden for better handling.
**Usage:** "The car flips too easily; lower the center of mass and raise the inertia on the roll axis."
**Related:** rigid body, angular velocity, torque accumulation, mass space / inverse mass
**Plain:** A description of how an object's weight is spread out, which decides how easily it starts or stops spinning.
**Simple:** A spinning skater turns faster with arms pulled in and slower with arms stretched out.

### angular velocity
**Meaning:** A vector giving the axis and rate of an object's rotation, usually in radians per second. Physics engines integrate it each step from applied torques and the inertia tensor.
**Usage:** "Clamp the angular velocity on the debris so small pieces don't spin like propellers."
**Related:** inertia tensor (moment of inertia), max angular velocity, rigid body, damping
**Plain:** How fast an object is spinning and around which direction.
**Simple:** A ceiling fan on high speed has a bigger angular velocity than one on low.

### collision response
**Meaning:** The stage after collision detection that decides what happens to the bodies: separating them, applying impulses or friction, or firing gameplay events such as damage and sounds.
**Usage:** "Detection is fine, the bug is in collision response: we push the player out along the wrong normal."
**Related:** collision detection, impulse / impulse resolution, contact normal, trigger volume
**Plain:** Once the game notices two things have touched, collision response decides what happens next: they bounce, stop, slide or trigger an effect.
**Simple:** A ball hitting a wall: noticing the hit is detection, the ball bouncing back is the response.

### deterministic physics (cross-platform determinism)
**Meaning:** A physics simulation that produces bit-identical results for the same inputs on every run and machine, which requires fixed timesteps, controlled floating-point behaviour and stable ordering. It enables lockstep multiplayer, rollback and exact replays.
**Usage:** "Replays desync on ARM, so our physics isn't actually deterministic across platforms yet."
**Related:** determinism (deterministic lockstep), fixed timestep, rollback netcode, floating-point
**Plain:** The physics gives exactly the same result every time and on every computer, given the same inputs. This lets games replay matches or sync players by sharing only button presses.
**Simple:** Two people following the same recipe to the gram and getting identical cakes, every single time.

### EPA (expanding polytope algorithm)
**Meaning:** An algorithm that runs after GJK reports an overlap between two convex shapes and expands a polytope inside their Minkowski difference to find the penetration depth and contact normal.
**Usage:** "GJK says they overlap; EPA gives us how deep and in which direction to push them apart."
**Related:** GJK algorithm (Gilbert-Johnson-Keerthi), Minkowski difference, contact normal, collision response
**Plain:** A method that, after two shapes are known to overlap, works out how deep they overlap and which direction to push them apart.
**Simple:** Two balloons squeezed together: this works out how far and which way to pull them so they just touch.

### GJK algorithm (Gilbert-Johnson-Keerthi)
**Meaning:** An iterative algorithm that tests whether two convex shapes intersect, or how far apart they are, by searching the Minkowski difference for the origin using only each shape's support function.
**Usage:** "Any convex collider works with GJK as long as you write a support function for it."
**Related:** Minkowski difference, EPA (expanding polytope algorithm), convex hull, collision detection
**Plain:** A fast method physics engines use to check whether two solid shapes with no dents or hollows touch, and how far apart they are if not.
**Simple:** Feeling around in the dark with a few well-chosen pokes to tell whether two boxes are touching.

### Minkowski sum and Minkowski difference
**Meaning:** The Minkowski sum adds every point of one shape to every point of another; the Minkowski difference (one shape plus the other mirrored) contains the origin exactly when the shapes overlap. Both turn shape-versus-shape tests into point tests and underlie GJK, EPA and swept tests.
**Usage:** "Inflate the obstacle by the player's box, the Minkowski sum, and then you only need to raycast a point."
**Related:** GJK algorithm (Gilbert-Johnson-Keerthi), EPA (expanding polytope algorithm), convex hull, sweeps / raycasts
**Plain:** A math trick that grows one shape by another so that checking whether two shapes touch becomes checking whether one point is inside a shape.
**Simple:** Instead of steering a wide car past a pole, shrink the car to a dot and make the pole fatter.

### position-based dynamics (PBD, XPBD)
**Meaning:** A simulation method that predicts positions, then directly moves particles to satisfy constraints such as distances, and derives velocities afterwards. XPBD adds compliance so stiffness is independent of iteration count; widely used for cloth, ropes and soft bodies.
**Usage:** "Switching the cloth to XPBD made stiffness stop changing whenever we tweaked iterations."
**Related:** cloth / soft body, rope physics (Verlet rope), constraint, Verlet integration
**Plain:** A way to simulate soft things like cloth by moving points straight to where the rules say they must be, then working out speed from that.
**Simple:** Pulling a necklace's beads back into place each moment so the chain keeps its length.

### semi-implicit Euler integration (symplectic Euler)
**Meaning:** A time-stepping method that updates velocity from forces first, then updates position using the new velocity. It is as cheap as explicit Euler but far more stable for oscillating systems, so most game physics engines use it.
**Usage:** "Swap to semi-implicit Euler and the springs stop gaining energy and exploding."
**Related:** Euler method (forward Euler, backward Euler), fixed timestep, leapfrog method (Verlet integration), rigid body
**Plain:** A simple way to move objects forward in time each frame: first update how fast they go, then move them using that new speed.
**Simple:** Pressing the gas, checking the new speed, then moving the car, instead of moving with yesterday's speed.

### Chaos physics (Unreal Chaos)
**Meaning:** Unreal Engine's built-in physics and destruction system, which replaced PhysX as the default in Unreal Engine 5. It covers rigid bodies, fracture via geometry collections, cloth, vehicles and networked physics.
**Usage:** "The building collapse is a Chaos geometry collection with fracture baked in the editor."
**Related:** physics engine (simulation engine), rigid body, destruction, vehicle physics
**Plain:** The physics system built into the Unreal game engine. It handles falling, colliding and breaking objects, such as walls that shatter.
**Simple:** The engine's built-in rulebook for how stacked crates topple and glass smashes.

### Jolt Physics
**Meaning:** An open-source, multithreaded 3D rigid-body physics engine written in C++, designed for games and VR. It is used in shipped console titles and is available in Godot and other engines.
**Usage:** "We moved the Godot project to Jolt and the stacking jitter went away."
**Related:** physics engine (simulation engine), rigid body, simulation island, collider (collision shape)
**Plain:** A free, open-source physics engine that game makers can plug in to simulate solid objects colliding, falling and stacking.
**Simple:** A ready-made rulebook for falling and bouncing that any game studio can drop into its game.

### heightfield collider (terrain collider)
**Meaning:** A collision shape defined by a regular grid of height samples rather than arbitrary triangles. It uses far less memory and gives faster queries than an equivalent triangle mesh, so engines use it for terrain.
**Usage:** "Use the heightfield collider for the landscape and only mesh colliders for the cliffs."
**Related:** heightmap terrain (heightfield), collider (collision shape), mesh collider, sweeps / raycasts
**Plain:** An invisible ground surface for collisions built from a grid of heights, which is cheaper for the game than describing every bump as triangles.
**Simple:** A bed of nails at different heights: you only need each nail's height to know where the ground is.

### simulation island
**Meaning:** A group of bodies connected by contacts or joints that must be solved together. Engines solve islands independently, often in parallel, and put a whole island to sleep when all its bodies are at rest.
**Usage:** "One jittering crate keeps the whole pile's island awake and the solver never sleeps it."
**Related:** sleep threshold, sequential impulse solver (PGS), rigid body, joints (articulation)
**Plain:** A cluster of objects that are touching or linked, so the physics handles them as one group and can pause the whole group when it stops moving.
**Simple:** A stack of plates is one group; the separate cup on the table is another.

### sequential impulse solver (projected Gauss-Seidel, PGS)
**Meaning:** An iterative constraint solver that walks contacts and joints one at a time, applying clamped impulses to fix each, and repeats for several iterations. It is the standard rigid-body solver in game engines because it is simple and robust.
**Usage:** "Stacks are wobbly because the sequential impulse solver only runs four iterations; try eight."
**Related:** impulse / impulse resolution, simulation island, constraint, warm starting
**Plain:** The part of a physics engine that fixes many touching objects by nudging them one pair at a time, repeating until things settle.
**Simple:** Straightening a row of crooked picture frames one by one, then going down the row again.

### ghost collisions (internal edge problem)
**Meaning:** Spurious contacts where a sliding object hits the internal edges between adjacent triangles or tiles, causing bumps, snags or sudden bounces on what should be a flat surface. Fixes include edge welding, chain shapes and contact filtering.
**Usage:** "The car hops at every tile seam; that's ghost collisions on internal edges."
**Related:** collision response, contact normal, mesh collider, tilemap
**Plain:** A glitch where a moving object catches on invisible seams between flat floor pieces, as if there were a tiny step.
**Simple:** A suitcase wheel catching on the gap between two perfectly level floor tiles.

### speculative contacts (speculative CCD)
**Meaning:** A cheap alternative to swept continuous collision detection that creates contacts for nearby pairs before they touch, letting the solver stop fast objects at the surface instead of tunnelling through. It can cause small ghost hits.
**Usage:** "Turn on speculative contacts for the bullets; full sweep CCD is too expensive here."
**Related:** CCD (Continuous Collision Detection), tunneling, contact offset, sequential impulse solver (PGS)
**Plain:** A shortcut that prepares for collisions just before they happen, so fast objects stop at walls instead of slipping through them.
**Simple:** Putting out your hand before reaching a door, so you stop even if you were walking fast.

### raycast vehicle (wheel collider)
**Meaning:** A vehicle model where each wheel is a ray or shape cast from the chassis downward, with suspension forces computed from hit distance, instead of simulating wheels as separate rolling bodies. It is stable and cheap.
**Usage:** "Our kart is a raycast vehicle: four suspension rays and a tyre friction curve."
**Related:** vehicle physics, raycasting (raycast, line trace), rigid body, suspension
**Plain:** A simple way to make game cars: instead of real round wheels, the car checks the distance to the ground under each corner and acts like a spring.
**Simple:** A table on four springs that measure the floor beneath each leg instead of real rolling wheels.

### rope physics (Verlet rope)
**Meaning:** Simulating ropes, chains and cables as a line of point masses joined by distance constraints, usually with Verlet or position-based integration, plus collision against the world.
**Usage:** "The grappling hook is a Verlet rope with twenty segments and a few constraint passes."
**Related:** position-based dynamics (PBD, XPBD), leapfrog method (Verlet integration), constraint, cloth / soft body
**Plain:** Game ropes made of a chain of small points that are kept a fixed distance apart, so they swing and drape naturally.
**Simple:** A string of beads where each bead is told to stay one finger-width from its neighbours.

### terminal velocity (max fall speed)
**Meaning:** A cap on how fast an object, usually the player, can fall. Games clamp fall speed to keep jumps readable, make landing controllable and stop fast bodies from tunnelling through thin floors.
**Usage:** "Clamp terminal velocity lower; on long drops the player falls through the one-way platforms."
**Related:** gravity scale, jump buffering, tunneling, character controller
**Plain:** The highest speed something is allowed to fall in a game, so long drops stay controllable and players do not pass through floors.
**Simple:** A parachute that stops you from falling any faster once you hit a certain speed.

### rigidbody constraints (freeze position, freeze rotation)
**Meaning:** Per-axis locks on a physics body that stop it moving or rotating along chosen axes, for example freezing rotation so a physics-driven character stays upright, or locking Z for a 2D-style game in 3D.
**Usage:** "Freeze X and Z rotation on the player's rigidbody or it tips over on slopes."
**Related:** rigid body, character controller, joints (articulation), physics engine (simulation engine)
**Plain:** Settings that stop a physics object from moving or turning in certain directions, like keeping a character from falling over.
**Simple:** A shopping trolley wheel locked so it can roll forward and back but never swivel sideways.

### collision detection
**Meaning:** Working out whether, where and how deeply game objects touch. Engines first discard distant pairs with a cheap broad phase, then test the exact shapes. Games use the result to stop movement, apply damage or trigger events, and fast objects need continuous checks.
**Usage:** "The sword passes through enemies, collision detection only samples once per physics step."
**Related:** collider, broad phase, continuous collision detection, hitbox
**Plain:** How the game notices that two things bump into each other.
**Simple:** Checking whether two people shook hands: first see who is even in the same room, then look at the hands.

### physics engine (physics simulation)
**Meaning:** The engine component that moves bodies under gravity and forces, finds contacts and resolves them with friction, bounce and joints in fixed time steps. It aims for results that look believable and stay stable, not for scientific accuracy. Examples include PhysX, Jolt and Box2D.
**Usage:** "Let the physics engine handle the debris, but keep the player on a custom controller."
**Related:** rigidbody, fixed timestep, constraint solver, collision detection
**Plain:** The part of a game that makes things fall, roll, bounce and collide in a believable way.
**Simple:** A stage crew that makes the tower topple convincingly when the ball hits it, so nobody has to animate each block by hand.

### mass (body mass)
**Meaning:** The property of a rigidbody that sets how strongly forces and impulses change its velocity and who gives way in a collision. Without air drag, heavy and light bodies fall equally fast. Very large mass differences make simulations unstable.
**Usage:** "Give the crate more mass so the player can't fling it across the room just by walking into it."
**Related:** rigidbody, force vs impulse, momentum, center of mass
**Plain:** How heavy an object counts as in the game. Heavy things are harder to push.
**Simple:** Flicking a ping-pong ball sends it flying, while the same flick hardly moves a bowling ball.

### velocity (linear velocity)
**Meaning:** A vector giving how fast and in which direction a body moves, in units per second. Game code reads it to drive animations or fall damage and may set it directly for instant, exact movement, which overrides whatever forces had built up.
**Usage:** "Set the vertical velocity to zero before the double jump, or falling fast eats the whole boost."
**Related:** acceleration, force vs impulse, rigidbody, delta time
**Plain:** How fast something is going and which way.
**Simple:** "Walking at two steps a second toward the door" tells you both the speed and the direction.

### acceleration (change of velocity)
**Meaning:** How much velocity changes each second, in size or direction. Games use it for gravity, thrust and for characters that take a moment to reach top speed or to stop. Tuning acceleration and deceleration separately strongly shapes how movement feels.
**Usage:** "The character feels icy because the ground acceleration is low and the stopping value is even lower."
**Related:** velocity, gravity scale, game feel, friction
**Plain:** How quickly something speeds up, slows down or turns.
**Simple:** A heavy shopping cart takes a few steps to get going, while a skipping child is at full speed at once.

### force vs impulse (AddForce modes)
**Meaning:** A force acts over time and is applied every physics step, like an engine. An impulse changes momentum at once, like a kick or a jump. Engines offer modes for both, some ignoring mass, and picking the wrong one gives results that are far too weak or strong.
**Usage:** "The jump calls AddForce with the default force mode once, it should be an impulse."
**Related:** rigidbody, mass, momentum, fixed timestep
**Plain:** A force is a steady push, an impulse is one sharp hit.
**Simple:** Leaning on a stalled car to get it rolling is a force. Kicking a football is an impulse.

### momentum (mass times velocity)
**Meaning:** The quantity of motion of a body, equal to its mass times its velocity. Collisions pass it between bodies, so a fast heavy object shoves others aside. Platformers also say momentum for keeping speed through jumps, slopes and swings.
**Usage:** "Keep the momentum when leaving the rope, stopping dead mid-air feels awful."
**Related:** mass, velocity, restitution, force vs impulse
**Plain:** How hard it is to stop something that is moving. Heavier and faster means harder.
**Simple:** You can catch a rolling marble with one finger, but a loaded cart rolling downhill at the same speed drags you along.

### torque (rotational force)
**Meaning:** The turning counterpart of force: it changes how fast a body spins around an axis. A push far from the center of mass produces more torque. Games apply it to wheels, rolling balls, spaceship turning and tumbling debris.
**Usage:** "Apply torque to the ball instead of force, so it rolls rather than slides."
**Related:** angular velocity, center of mass, inertia, joint motor
**Plain:** A twisting push that makes something spin.
**Simple:** Pushing a door near the handle swings it easily, pushing next to the hinge barely moves it.

### center of mass (COM, center of gravity)
**Meaning:** The point where a body's mass effectively balances. Forces through it move the body without spinning it. Engines compute it from the colliders, and developers often lower it on vehicles so they don't roll over in every turn.
**Usage:** "The truck keeps flipping, move its center of mass down below the chassis."
**Related:** torque, inertia, anti-roll bar, rigidbody
**Plain:** The balance point of an object. Where it sits decides whether the object tips over easily.
**Simple:** A toy that always stands up again has its weight hidden at the bottom, so it can't stay lying down.

### collision vs trigger
**Meaning:** A solid collider physically stops or pushes other bodies and reports the contact. A trigger lets them pass through and only reports the overlap. Triggers suit pickups, checkpoints and area effects, while walls and floors need real collisions.
**Usage:** "The coin bumps the player backwards, it should be a trigger and not a solid collider."
**Related:** collider, trigger volume, layer collision matrix, hitbox
**Plain:** Some invisible shapes block you like a wall. Others just notice you passing through.
**Simple:** A closed door stops you. A doorbell sensor beam lets you walk on but knows you came by.

### layer collision matrix (collision matrix)
**Meaning:** A settings table that decides which physics layers can collide or trigger each other, for example so that enemy bullets ignore enemies. It avoids special checks in code and saves performance by never testing pairs that don't matter.
**Usage:** "Your pickup passes through the player because those two layers are unchecked in the collision matrix."
**Related:** physics layer, collision mask, broad phase, physics optimization
**Plain:** A checklist of which kinds of things can bump into which other kinds.
**Simple:** A school timetable of who shares the playground: some groups meet, others never see each other.

### shape cast (sphere cast, box cast, capsule cast)
**Meaning:** A query that sweeps a volume such as a sphere or capsule along a path and returns what it would hit first. It catches things a thin ray slips past, and is used for ground checks, camera collision and character movement.
**Usage:** "Use a sphere cast for the ground check, a single ray falls into every crack."
**Related:** raycast, overlap query, continuous collision detection, character controller
**Plain:** The game checks ahead of time what a shape would bump into if it moved in a certain direction.
**Simple:** Before carrying a wide table through a hallway, you picture the whole table moving, not just a string stretched down the middle.

### raycast all (multi-hit raycast)
**Meaning:** A ray query that returns every collider along the line instead of stopping at the first, used for piercing shots or for checking what lies between two points. The results are not always sorted by distance, so sort them when order matters.
**Usage:** "The sniper uses raycast all, then we sort the hits and stop at the first wall."
**Related:** raycast, shape cast, non-alloc physics query, hitscan
**Plain:** The game draws an invisible line and lists everything the line passes through.
**Simple:** Pushing a skewer through a stack of food and then seeing every piece that ended up on it.

### ray origin inside collider (raycast ignores self)
**Meaning:** A common source of raycast surprises. A ray starting inside a shape usually doesn't report that shape, as with Unity's 3D raycasts, while other settings or engines can report an immediate hit on yourself. Fix it with layer masks or by moving the start point.
**Usage:** "The ground ray starts at the feet, already inside the floor, so it detects nothing."
**Related:** raycast, layer collision matrix, ground normal, shape cast
**Plain:** Where an invisible test line begins matters. Starting inside an object can make the game miss it or only see yourself.
**Simple:** Looking for your house from inside the living room: you never see the outer walls you are standing within.

### non-alloc physics query (OverlapSphereNonAlloc, reused hit buffer)
**Meaning:** A query that writes its results into an array you provide and returns how many it filled, instead of creating a new array each call. It avoids garbage in code that runs every frame. Results beyond the array's size are dropped.
**Usage:** "Use OverlapSphereNonAlloc with a buffer of 32, and log a warning if it comes back full."
**Related:** GC spike, overlap query, raycast all, object pooling
**Plain:** The game reuses the same list for its search results instead of making a new one every time.
**Simple:** Wiping one whiteboard and writing on it again, rather than taking a fresh sheet of paper for every note.

### static and dynamic friction (coefficient types)
**Meaning:** Static friction resists the start of sliding, dynamic friction slows a body that is already sliding and is usually lower. Engines let you set both on a physics material, which controls whether a crate stays put on a ramp and how far it slides.
**Usage:** "Raise static friction so crates don't creep down the ramp, but keep dynamic lower so pushing feels smooth."
**Related:** physics material, restitution, ground normal, slope
**Plain:** It takes more effort to get something sliding than to keep it sliding. The game can imitate both.
**Simple:** A heavy box refuses to budge, then suddenly gives way and is easier to keep pushing.

### fixed joint (weld joint)
**Meaning:** A physics constraint that keeps two bodies at the same relative position and rotation, as if welded. It is used to stick objects together at runtime. Under heavy load it can flex slightly, so permanent parts are better combined into one compound body.
**Usage:** "Add a fixed joint when the sticky bomb lands, and remove it when it explodes."
**Related:** breakable joint, compound collider, constraint solver, joint drift and stretch
**Plain:** It glues two objects together so they move as one.
**Simple:** Taping two boxes together: push one and the other comes along, though a hard enough jolt makes the tape give a little.

### ball-and-socket joint (point joint, cone twist)
**Meaning:** A constraint that holds two bodies together at one point while letting them rotate around it freely or within limits. A cone twist variant limits swing and twist separately, which suits ragdoll shoulders and hips.
**Usage:** "The ragdoll arm spins all the way round, set cone and twist limits on the shoulder joint."
**Related:** ragdoll, hinge joint, configurable joint, constraint solver
**Plain:** A connection that lets one part swing in many directions while staying attached, like a shoulder.
**Simple:** A desk lamp head on a round knob: you can tilt and turn it almost anywhere, but it stays on.

### slider joint (prismatic joint)
**Meaning:** A constraint that lets one body move only along a single axis relative to another, usually between set limits, without rotating against it. Games use it for sliding doors, elevators, pistons and drawers.
**Usage:** "Put the drawer on a slider joint with limits so players can't pull it out of the desk."
**Related:** hinge joint, joint motor, configurable joint, moving platform
**Plain:** A connection that only lets something slide back and forth in a straight line.
**Simple:** A curtain on its rail: it moves left or right, never forward and never upside down.

### configurable joint (6DoF joint)
**Meaning:** A general-purpose constraint where each of the three movement and three rotation axes can be locked, limited or left free, often with springs and motors. It can imitate most other joints, but its many settings make it harder to tune.
**Usage:** "A hinge can't do that, use a configurable joint and lock everything except the two axes you need."
**Related:** slider joint, ball-and-socket joint, joint motor, constraint solver
**Plain:** A do-it-yourself connection where you choose exactly which ways the parts may move. 6DoF means six degrees of freedom.
**Simple:** An office chair with levers for everything: height, tilt and swivel can each be locked or released separately.

### joint motor (motorized hinge)
**Meaning:** A joint setting that actively drives movement toward a target speed or position, limited by a maximum force. It powers wheels, automatic doors, turrets and active ragdolls, and stalls naturally when something heavier than its strength blocks it.
**Usage:** "Lower the joint motor's maximum force so the door can't crush the player through the floor."
**Related:** torque, slider joint, configurable joint, PD controller
**Plain:** A small invisible engine that moves a connected part by itself.
**Simple:** An electric window in a car: it drives the glass up, but only with limited strength.

### breakable joint (break force)
**Meaning:** A joint with a force or torque threshold at which the engine removes it, letting the parts separate. It makes bridges that collapse, doors that get ripped off and destructible structures. Thresholds need tuning, since impact spikes can break them unexpectedly.
**Usage:** "Set a break force on each plank so the bridge snaps when the cart rolls on it."
**Related:** fixed joint, destructible environment, impulse, joint drift and stretch
**Plain:** A connection that snaps when it is pulled or twisted too hard.
**Simple:** A paper chain holds its own weight happily, but one strong tug and a link gives way.

### joint drift and stretch (joint instability)
**Meaning:** Chains and ragdolls where joined bodies visibly separate, sag or shake because the solver can't satisfy all constraints in one step. More solver iterations, smaller time steps, similar masses and shorter chains help.
**Usage:** "The wrecking ball chain stretches like rubber, even out the masses and raise the solver iterations."
**Related:** constraint solver, mass ratio problem, fixed timestep, ragdoll
**Plain:** Linked objects that should stay together start pulling apart or wobbling.
**Simple:** A long line of children holding hands and running: the farther along the line, the harder it is to keep the grip.

### mass ratio problem (heavy on light stacking)
**Meaning:** Instability that appears when a very heavy body rests on or hangs from a much lighter one. The iterative solver converges poorly, so the light body sinks, jitters or shoots out. Keeping masses within a modest range avoids it.
**Usage:** "A 500 kilo anvil on a 1 kilo shelf is a mass ratio problem, fake the weight instead."
**Related:** mass, constraint solver, joint drift and stretch, stacking stability
**Plain:** The physics gets confused when something very heavy presses on something very light.
**Simple:** Stacking a brick on a sponge cake in the real world squashes it. In a game the cake may instead fly across the room.

### stacking stability (box stack jitter)
**Meaning:** How well piles of bodies stay still. Small errors in contact solving add up through a stack, so tall towers wobble or topple. Better solver settings, sleeping, contact caching and fewer layers keep them calm.
**Usage:** "The crate tower falls over on its own after ten boxes, check the stacking stability settings."
**Related:** constraint solver, sleeping rigidbody, warm starting, jittering bodies
**Plain:** Whether a pile of things in the game stands quietly or shakes and falls by itself.
**Simple:** A tower of wooden blocks on a trembling table: each block adds a little wobble to the ones above.

### physics explosion (exploding ragdoll)
**Meaning:** Bodies suddenly flying apart at huge speed, typically because they spawned overlapping, a joint limit conflicts or a collider passed deep into another. The solver pushes them out with large corrections. Capping depenetration speed and fixing the overlap helps.
**Usage:** "The ragdoll explodes because the arm colliders start inside the torso."
**Related:** ragdoll, constraint solver, joint drift and stretch, tunneling
**Plain:** A glitch where objects or bodies suddenly shoot off in all directions.
**Simple:** Squeezing two springs into the same tiny box: the moment it opens, both leap out.

### jittering bodies (physics jitter)
**Meaning:** Objects that tremble at rest or appear to stutter while followed by the camera. Shaking usually comes from solver corrections or overlaps. Visual stutter often comes from physics updating at a different rate than rendering, which interpolation fixes.
**Usage:** "The car only jitters on screen, turn on interpolation for its rigidbody."
**Related:** interpolation, fixed timestep, stacking stability, camera follow
**Plain:** Things in the game shiver or stutter although they should move smoothly or lie still.
**Simple:** Two clocks ticking at slightly different speeds: watch one by the beat of the other and it seems to hiccup.

### moving a rigidbody by transform (teleporting physics objects)
**Meaning:** Setting a physics body's position directly instead of through the physics API. The engine sees a teleport, so the body may end up inside walls, push others violently or skip contacts. It is fine for respawns, but not for continuous movement.
**Usage:** "You're setting transform.position on a rigidbody every frame, that's why it walks through walls."
**Related:** MovePosition and MoveRotation, kinematic body, rigidbody, tunneling
**Plain:** Placing an object somewhere instantly, so the game never checks what was in the way.
**Simple:** Picking up a chess piece and setting it down beyond a wall, compared with sliding it until it bumps into the wall.

### MovePosition and MoveRotation (kinematic movement)
**Meaning:** Unity rigidbody methods that move a body to a target during the next physics step. On a kinematic body this lets it push and carry dynamic objects properly, with interpolation intact. A kinematic body moved this way is still not stopped by walls.
**Usage:** "Move the elevator with MovePosition in FixedUpdate so the crates ride along."
**Related:** kinematic body, moving a rigidbody by transform, FixedUpdate, moving platform
**Plain:** The proper way to steer a game object that moves by a set path, so that things it touches react to it.
**Simple:** A train on its track shoves a balloon out of the way, but the balloon can never push the train off course.

### ground normal (floor normal)
**Meaning:** The direction pointing straight out of the surface under a character, taken from a contact or a cast. Its angle to up gives the slope, which decides whether the character may walk or slides, and movement is often projected along it.
**Usage:** "Project the move direction onto the ground normal so running downhill doesn't launch you into little hops."
**Related:** shape cast, slope limit, character controller, dot product
**Plain:** An arrow sticking straight up out of the floor, which tells the game how steep the floor is.
**Simple:** A flag planted upright in a hillside leans differently on a steep slope than on flat grass.

### conveyor belt physics (surface velocity)
**Meaning:** Making a surface carry objects while its collider stays in place, by giving contacts a tangential velocity. Some engines offer this directly, such as a constant linear velocity on static bodies in Godot, otherwise code adds velocity to whatever is touching.
**Usage:** "Set a surface velocity on the belt instead of animating the collider forward and snapping it back."
**Related:** friction, moving platform, kinematic body, static body
**Plain:** A floor that moves things along even though the floor itself doesn't go anywhere.
**Simple:** The belt at a supermarket checkout: the counter stays put while your shopping travels toward the till.

### point gravity (planet gravity, gravity zones)
**Meaning:** Gravity that pulls toward a point or a chosen direction inside an area, replacing or adding to the global downward pull. It can weaken with distance. Games use it for small planets, black holes, wall walking and low gravity rooms.
**Usage:** "Give each moon its own gravity zone, and blend between them so the ship doesn't snap."
**Related:** spherical world movement, gravity scale, magnet force, wind force
**Plain:** Things fall toward a chosen spot, such as the middle of a tiny planet, instead of just downward.
**Simple:** Ants on an orange: wherever they walk, "down" means toward the middle of the fruit.

### spherical world movement (walking on planets)
**Meaning:** Controlling a character on a round surface by treating the direction away from the planet's center as up. Each step the character and camera are rotated to match, and movement, jumping and ground checks all use that local up instead of the world axis.
**Usage:** "On the planet level the camera flips at the south pole because it still assumes world up."
**Related:** point gravity, quaternion, ground normal, character controller
**Plain:** Letting a character walk all the way around a ball-shaped world without falling off or tipping over.
**Simple:** People on opposite sides of the Earth both feel upright, because each one's "up" points away from the ground under them.

### magnet force (attraction force)
**Meaning:** A force that pulls chosen bodies toward a point, often growing stronger as they get closer, within a set radius. It drives coin magnets and gravity guns. Damping and a cap on speed stop objects from overshooting and orbiting forever.
**Usage:** "The coin magnet makes coins circle the player, add damping or just steer them straight in."
**Related:** explosion force, point gravity, PD controller, pickup
**Plain:** An invisible pull that draws objects toward something.
**Simple:** A vacuum cleaner nozzle near crumbs: the closer they are, the faster they jump in.

### explosion force (radial impulse)
**Meaning:** A one-time impulse applied to every body within a radius, directed away from the blast center and usually fading with distance. Adding some upward lift looks more dramatic, and a line-of-sight check stops the blast from reaching through walls.
**Usage:** "Find everything in the radius and add a radial impulse, but raycast first so cover actually works."
**Related:** force vs impulse, magnet force, overlap query, splash damage
**Plain:** A sudden shove that throws nearby things away from a blast.
**Simple:** Jumping into a pile of leaves: they scatter outward, the closest ones farthest.

### wind force (force volume)
**Meaning:** A region that applies a steady or gusting push to bodies, particles or cloth inside it. Games use it for fans, updrafts and storms. It is often scaled by exposed area or a per-object factor so light things react more than heavy ones.
**Usage:** "The updraft is a force volume above the vent, and the glider gets a much bigger multiplier than the player."
**Related:** trigger volume, drag, point gravity, cloth simulation
**Plain:** An invisible zone that blows things in one direction.
**Simple:** A fan in a doorway: a paper napkin flies across the room, a shoe stays where it is.

### pendulum swing
**Meaning:** The back-and-forth motion of a weight on a rope or rod, used for swinging traps, wrecking balls and grapple hooks. It can be simulated with a joint or computed from the angle, which is more predictable for timing puzzles and multiplayer.
**Usage:** "Drive the blade trap with a sine of time so the pendulum swing stays identical for every player."
**Related:** hinge joint, Verlet integration, grappling hook, damping
**Plain:** The swaying of something hanging from a rope, and how a game recreates it.
**Simple:** A child on a swing: fastest at the bottom, pausing for a moment at each high point.

### trajectory formula (projectile motion equation)
**Meaning:** Without air drag, position equals start plus velocity times time plus half gravity times time squared. Games use it to draw aiming arcs and predict landing spots. The physics engine moves in steps, so its path can differ slightly from the formula.
**Usage:** "Plot the grenade arc with the trajectory formula and stop the line at the first raycast hit."
**Related:** launch velocity to hit a target, gravity scale, raycast, physics scene
**Plain:** A short calculation that tells where a thrown object will be at any moment.
**Simple:** A stone tossed forward keeps moving ahead at a steady pace while gravity bends its path more and more downward.

### launch velocity to hit a target (ballistic aiming)
**Meaning:** Solving the projectile equations backwards: given start, target and gravity, find the velocity that lands the shot. With a fixed speed there can be a flat and a high arc, or none if out of range. Moving targets also need their future position estimated.
**Usage:** "Compute the launch velocity from a chosen flight time, so the catapult always hits the marker."
**Related:** trajectory formula, gravity scale, lead targeting, vector math
**Plain:** Working out how hard and at what angle to throw so that something lands exactly where you want.
**Simple:** Tossing paper into a bin: you can throw it flat and fast or high and gentle, and both can go in.

### Magnus effect (curving ball)
**Meaning:** The sideways force on a spinning object moving through air, which bends its flight. Physics engines usually don't simulate it, so sports games add a force based on the cross product of spin and velocity, with a strength tuned by feel.
**Usage:** "The free kick doesn't bend, we need to add the Magnus force from the ball's angular velocity."
**Related:** torque, angular velocity, cross product, drag
**Plain:** A spinning ball curves in the air instead of flying straight.
**Simple:** A table tennis ball hit with a brushing stroke dips or swerves just before it reaches the other player.

### suspension (spring and damper wheel)
**Meaning:** In game vehicles, each wheel is often a ray or shape cast downward with a spring that pushes the body up by how much it is compressed and a damper that stops bouncing. Stiffness, travel length and damping decide the ride.
**Usage:** "The buggy keeps bouncing after a jump, raise the damper on the suspension."
**Related:** raycast vehicle, damping, anti-roll bar, tire friction curve
**Plain:** Invisible springs that let a car in a game soak up bumps and keep its wheels on the ground.
**Simple:** Bending your knees when you land from a step, then settling instead of bouncing up and down.

### tire friction curve (slip angle, slip ratio)
**Meaning:** A curve giving tire grip as a function of how much the wheel slips, sideways as slip angle or lengthwise as slip ratio. Grip rises to a peak and then falls, and the shape of that drop decides whether a car drifts gently or spins out.
**Usage:** "Flatten the tire friction curve after the peak so beginners can recover from a drift."
**Related:** suspension, downforce, friction, drifting
**Plain:** A rule for how well a game car's tires hold the road when they start to slide.
**Simple:** Running on a smooth floor: a gentle turn holds, a sharp one makes your shoes skid and you lose grip.

### anti-roll bar
**Meaning:** In vehicle physics, a force that links the left and right wheels of an axle: when one suspension compresses much more than the other, it pushes to even them out. This reduces body lean and rolling over in corners, and changes how the car oversteers.
**Usage:** "Add an anti-roll bar force per axle before you start faking the center of mass any lower."
**Related:** suspension, center of mass, tire friction curve, torque
**Plain:** A part that keeps a car from leaning too far and tipping in sharp turns.
**Simple:** Two friends linking arms on a bumpy bus: when one starts to topple, the other holds them level.

### downforce
**Meaning:** A force pushing a vehicle toward the road that grows with speed, usually with its square in real aerodynamics. Games add it to give fast cars more grip and keep them from flying off small bumps, often beyond what would be realistic.
**Usage:** "Scale downforce with speed, or the car floats over every crest at top speed."
**Related:** tire friction curve, suspension, drag, velocity
**Plain:** The faster the car goes, the harder it is pressed onto the road.
**Simple:** A racing car wing works like an airplane wing turned upside down: the faster the car goes, the harder it gets pressed onto the track.

### PD controller (proportional-derivative control)
**Meaning:** A formula that applies force in proportion to the distance from a target, minus a term proportional to the current speed. The first part pulls, the second damps, so objects settle without endless wobble. Games use it for hovering, held objects and active ragdolls.
**Usage:** "Hold the grabbed crate with a PD controller so it still collides instead of clipping through walls."
**Related:** PID controller, damping, joint motor, spring
**Plain:** A way to steer an object to a spot: pull harder when it is far, brake when it is moving fast.
**Simple:** Parking a car: you roll briskly when the space is far and ease off as you approach, so you don't overshoot.

### PID controller in games (hover and steering control)
**Meaning:** A PD controller with an added integral term that sums up past error and removes a lasting offset, such as a hovercraft sinking under gravity. Games use it for drones, ships and autopilots. The integral needs a limit so it doesn't build up and overshoot.
**Usage:** "The drone hovers a bit below the target, add some integral gain but clamp it."
**Related:** PD controller, feedback loop, damping, fixed timestep
**Plain:** A self-correcting rule that keeps adjusting until something stays where it should. PID stands for proportional, integral, derivative.
**Simple:** Holding a shower at the right warmth: react to the current chill, how fast it changes and how long it has been too cold.

### Verlet integration
**Meaning:** A way of stepping motion that computes the new position from the current and previous positions plus acceleration, without storing velocity. Moving points to satisfy distance constraints then works naturally, which makes it popular for ropes, cloth and simple ragdolls.
**Usage:** "The rope is just Verlet points with a few constraint passes, no rigidbodies at all."
**Related:** explicit Euler integration, mass-spring system, constraint solver, cloth simulation
**Plain:** A way to move points by looking at where they were a moment ago and continuing in that direction.
**Simple:** From two snapshots of a rolling marble you can guess where it will be in the next one.

### explicit Euler integration (forward Euler)
**Meaning:** The simplest physics step: advance position using the current velocity, then update velocity from the current acceleration. It is easy but adds energy in oscillating systems such as springs, which can blow up. Updating velocity first, called semi-implicit Euler, behaves much better.
**Usage:** "The spring explodes with explicit Euler, just update velocity before position."
**Related:** Verlet integration, Runge-Kutta integration, fixed timestep, energy gain bug
**Plain:** The most basic way to calculate movement in small steps. It is quick but can drift badly wrong.
**Simple:** Walking a curved path blindfolded by taking each step in the direction you faced before, you slowly stray outward.

### Runge-Kutta integration (RK4)
**Meaning:** A method that samples the forces at several points within one time step and blends them into one update. The fourth order version is far more accurate than Euler for smooth motion such as orbits, at several times the cost, and handles sudden collisions no better.
**Usage:** "Use RK4 for the orbit preview, otherwise the predicted path slowly spirals away from the planet."
**Related:** explicit Euler integration, Verlet integration, fixed timestep, trajectory formula
**Plain:** A more careful way to calculate movement: it looks ahead a few times before deciding each step.
**Simple:** Before crossing a winding stretch you check the bend at the start, middle and end, then pick your direction.

### energy gain bug (bouncing higher each time)
**Meaning:** A simulation that adds energy it shouldn't, so balls bounce ever higher, springs swing wider or orbits spiral. Causes include crude integration, restitution above one, large time steps and depenetration pushes. Damping hides it, a better integration step fixes it.
**Usage:** "Each bounce is a little higher than the last, that's an energy gain bug in our integration."
**Related:** restitution, explicit Euler integration, damping, fixed timestep
**Plain:** A glitch where something keeps getting faster or bouncing higher with nothing pushing it.
**Simple:** A dropped ball that returns above your hand each time, until it finally hits the ceiling.

### cloth self-collision
**Meaning:** Preventing parts of a simulated fabric from passing through other parts of the same piece, by keeping particles or triangles a minimum distance apart. It is expensive, so games enable it only where folds are visible or fake thickness with simpler shapes.
**Usage:** "The cape folds through itself when you spin, but cloth self-collision costs too much on mobile."
**Related:** cloth simulation, mass-spring system, Verlet integration, clipping
**Plain:** Stopping a game's cape or curtain from sinking through its own folds.
**Simple:** A real tablecloth piles up in layers. Without this check, a virtual one would melt through itself.

### mass-spring system
**Meaning:** A soft object modeled as points with mass connected by springs with damping. It imitates cloth, jelly, hair and soft creatures cheaply. Stiff springs need small time steps or position-based methods, or the system becomes unstable.
**Usage:** "The jelly enemy is a mass-spring system driving the vertices of its mesh."
**Related:** soft body, Verlet integration, cloth self-collision, damping
**Plain:** Many little weights joined by springs, which together wobble like something soft.
**Simple:** A net of beads tied with rubber bands: poke it and it dents, let go and it wobbles back.

### smoothed-particle hydrodynamics (SPH)
**Meaning:** A fluid method that represents liquid as particles, each estimating density and pressure from its neighbors and pushing away when crowded. Games use simplified, often GPU-based versions for splashes and blood, tuned to look convincing more than to be accurate.
**Usage:** "The slime puzzle uses SPH on the GPU, with a neighbor grid so each particle checks only nearby ones."
**Related:** fluid simulation, compute shader, spatial hashing, falling sand simulation
**Plain:** Faking water with lots of tiny dots that push each other apart when they get too close.
**Simple:** A crowd in a small room: everyone shuffles away from the tightest spot, and together they seem to flow.

### falling sand simulation (cellular automata physics)
**Meaning:** A grid where each cell holds a material and follows local rules every step: sand falls and slides, water spreads, fire burns wood. Complex behavior emerges from simple rules. Updating only active chunks keeps large worlds fast.
**Usage:** "In the falling sand layer, mark a cell as moved or it drops several rows in one update."
**Related:** cellular automaton, voxel, chunk, emergent gameplay
**Plain:** A world made of tiny squares, where each one follows easy rules like "fall if the space below is empty".
**Simple:** A mosaic whose tiles shift by themselves: sand tiles drop into gaps, water tiles creep sideways.

### 2D physics vs 3D physics (separate physics worlds)
**Meaning:** Engines such as Unity and Godot run 2D and 3D physics as separate systems with their own bodies, colliders, queries and settings. A 2D collider never touches a 3D one, and calling the wrong raycast or callback silently finds nothing.
**Usage:** "Your trigger never fires because the player has a Collider2D and the zone is a 3D box collider."
**Related:** collider, Box2D, physics scene, raycast
**Plain:** The flat physics and the deep physics of a game engine don't know about each other.
**Simple:** A drawing of a ball can't knock over a real vase, however close you hold the paper.

### edge collider and polygon collider (2D colliders)
**Meaning:** Two Unity style 2D shapes. An edge collider is a line of connected segments with no inside, good for ground and borders. A polygon collider is a closed outline with an interior, which can follow irregular sprites but costs more than boxes or circles.
**Usage:** "Use an edge collider for the level floor, the player can't get stuck inside a line."
**Related:** collider, tilemap, composite collider, tunneling
**Plain:** Invisible outlines in flat games: either just a line to stand on, or a full shape around an object.
**Simple:** A clothesline is an edge. A cookie cutter is a polygon that encloses a space.

### CharacterVirtual (Jolt character)
**Meaning:** A character controller class in the Jolt physics library that is not a normal rigid body. It moves by running collision queries against the world, giving precise control over slopes, steps and moving ground. Pushing and being noticed by other bodies need extra handling.
**Usage:** "With CharacterVirtual the enemies' sensors miss the player unless we give it an inner body."
**Related:** Jolt Physics, character controller, shape cast, kinematic body
**Plain:** A ready-made way to move a game character by checking the surroundings, rather than letting physics toss it around.
**Simple:** A careful walker with a cane who feels for walls and steps, instead of a ball rolling into them.

### physics scene (separate physics world)
**Meaning:** An additional, isolated simulation that you can step by hand, separate from the main world. Copying the relevant colliders into it lets a game preview bounces and trajectories or resimulate a few objects without disturbing what players see.
**Usage:** "Spawn copies of the walls in a second physics scene and step it ahead to draw the shot preview."
**Related:** trajectory formula, fixed timestep, rollback netcode, 2D physics vs 3D physics
**Plain:** A hidden practice copy of the game's physics, where things can be tried out without affecting the real game.
**Simple:** A billiards player rehearsing a shot on an imaginary table before touching the real balls.
