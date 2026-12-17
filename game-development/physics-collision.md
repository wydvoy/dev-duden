### rigid body
**Meaning:** A solid object that maintains its shape and mass distribution; simulated via integration of forces and torques without deformation.
**Usage:** "The rigid body receives impulse from the explosion; it flies outward with the correct mass."
**Related:** mass, inertia tensor, force integration, collision

### collision layer / mask
**Meaning:** Bits that determine which objects can collide with which; a body's mask must intersect with another's layer for a contact to be generated.
**Usage:** "The player capsule uses layer 1; the environment uses layer 2; masks prevent player clipping through walls."
**Related:** bitmask, collision filtering, collision group, layer assignment

### CCD (Continuous Collision Detection)
**Meaning:** A technique to prevent tunneling by tracing continuous paths between frames for fast-moving objects; sweeps the shape along the trajectory.
**Usage:** "CCD stops the bullet from tunneling through the thin wall at high velocity."
**Related:** ray-shape sweep, tunneling prevention, substepping, impact time

### sweeps / raycasts
**Meaning:** Querying the physics world for the first collision along a ray or with a swept shape from a start to end point.
**Usage:** "Sweep the grenade's path; if it hits a player, register damage at the impact point."
**Related:** hit point, normal, fraction, collision filter

### joints (articulation)
**Meaning:** Constraints that connect two bodies and restrict their relative motion (hinge, ball-and-socket, slider).
**Usage:** "The hinge joint connects the door to its frame; the torque motor opens it at 90 degrees per second."
**Related:** constraint, degrees of freedom, limit, motor

### cloth / soft body
**Meaning:** A deformable simulation that responds to forces, collisions, and internal pressure; often vertex-based or particle-based.
**Usage:** "Cloth simulation follows the character's skeleton; the wind force affects the cloth velocity."
**Related:** particle chain, self-collision, collision mesh, pressure

### physics timestep
**Meaning:** The fixed time interval (e.g. 1/60s) at which the physics engine integrates forces and updates body states.
**Usage:** "Fixed timestep at 60Hz ensures deterministic behavior across frame rate variance."
**Related:** substep, accumulator, variable timestep, determinism

### tunneling
**Meaning:** A penetration error where a fast-moving object passes completely through a thin collider between physics frames without registering a collision.
**Usage:** "The high-velocity bullet tunnels through the glass; we enable CCD or increase substeps."
**Related:** CCD, sweep tests, substepping, collision margin

### collision margin
**Meaning:** A distance buffer around colliders that prevents tiny penetration errors from causing continuous collision detection triggers.
**Usage:** "A 0.1f collision margin prevents the character from jittering when standing on thin geometry."
**Related:** penetration depth, jitter prevention, collider offset, skin width

### broadphase
**Meaning:** The first stage of the collision detection system that quickly rejects pairs of objects that cannot possibly collide based on bounding volumes.
**Usage:** "The broadphase uses AABBs to cull 90% of object pairs before the narrowphase runs."
**Related:** bounding volume, AABB, SAP, grid, narrowphase

### narrowphase
**Meaning:** The second stage of collision detection that determines exact contact points between two colliders that passed the broadphase.
**Usage:** "The narrowphase GJK-EPA algorithm finds the penetration depth and contact normal between two convex shapes."
**Related:** GJK, EPA, contact manifold, penetration depth, convex hull

### impulse / impulse resolution
**Meaning:** A sudden change in momentum applied during a collision; computed from the collision impulse and body mass.
**Usage:** "The impulse from the collision changes the player's velocity; the resulting motion feels responsive."
**Related:** momentum change, collision force, mass, velocity update

### friction model
**Meaning:** A model that determines how much tangential velocity is preserved during a collision; commonly Coulomb friction or restitution.
**Usage:** "We use a friction coefficient of 0.6 for the player capsule; sliding feels natural without excessive slowing."
**Related:** Coulomb friction, restitution, contact tangent, surface friction

### restitution
**Meaning:** The ratio of relative velocity after/before collision along the surface normal; determines how "bouncy" a collision is.
**Usage:** "A restitution of 0.5 makes the ball bounce half as high as it fell; the coefficient controls energy retention."
**Related:** coefficient of restitution, bounce, energy loss, contact normal

### contact offset
**Meaning:** A small distance added to the collision detection to prevent self-collisions and resolve penetrations deterministically.
**Usage:** "A contact offset of 0.01f prevents the character from self-intersecting when crouching in tight spaces."
**Related:** penetration resolution, skin width, jitter prevention, collision margin

### collision group
**Meaning:** A named group that organizes colliders; only colliders in interacting groups generate contacts.
**Usage:** "We put the player and enemies in group 'interact'; bullets and scenery are in group 'ignore'."
**Related:** layer mask, bitmask, group filtering, collision matrix

### character controller
**Meaning:** A specialized collision system for player characters that handles standing, walking, sliding, and slope following.
**Usage:** "The character controller slides along walls rather than stopping abruptly; the collision offset prevents floor jitter."
**Related:** capsule collider, up vector, slide along normal, step offset

### ragdoll
**Meaning:** A simulation of a skeleton's physics after a character becomes ragdoll-enabled; typically involves disabling the character controller and simulating all joints.
**Usage:** "On death, we switch from the character controller to the ragdoll simulation; all bones simulate physically."
**Related:** physics simulation, joint constraints, inertia tensor, mass distribution

### kinematic body
**Meaning:** A body that can be moved by code but participates in collision detection without being affected by forces or mass.
**Usage:** "The moving platform is a kinematic body; it slides the player along with it when stood upon."
**Related:** static body, dynamic body, character controller, mass properties

### static body
**Meaning:** A body that does not move and does not have mass; used for level geometry and scenery that never changes.
**Usage:** "The level walls are static bodies; they never move even when the player pushes against them."
**Related:** kinematic body, dynamic body, world geometry, level design

### dynamic body
**Meaning:** A body that has mass and is affected by forces, gravity, and collision reactions; the main type for moving objects.
**Usage:** "The rigid body is a dynamic sphere; gravity pulls it down and it bounces on collision."
**Related:** mass, forces, gravity, rigid body, kinematic body

### mass space / inverse mass
**Meaning:** The mass of a body stored as either mass or inverse-mass (1/m) for computational efficiency in impulse calculations.
**Usage:** "We store inverse mass to avoid division by zero; a zero inverse mass means the body is infinite."
**Related:** mass, inverse mass, mass ratio, impulse scalar

### impulse scalar
**Meaning:** The magnitude of the collision impulse divided by the sum of inverse masses; determines the velocity change per body.
**Usage:** "The impulse scalar is 2.5; the first body gains 1.5 velocity and the second gains 1.0."
**Related:** impulse, inverse mass, velocity change, collision severity

### penetration depth
**Meaning:** The amount by which two colliders overlap along the contact normal; used to resolve the collision.
**Usage:** "A penetration depth of 0.02f requires a corrective impulse to push the bodies apart."
**Related:** contact offset, resolution, corrective impulse, penetration normal

### contact normal
**Meaning:** The unit vector perpendicular to the collision surface at the contact point; determines the direction of the impulse.
**Usage:** "The contact normal points upward; the impulse pushes the object away from the surface."
**Related:** penetration depth, impulse direction, surface normal, collision manifold

### friction coefficient
**Meaning:** A value (typically 0-1) that determines how much tangential velocity is preserved during sliding contact.
**Usage:** "A friction coefficient of 0.8 makes the player slow down quickly when moving on a slope; low values slide further."
**Related:** friction model, Coulomb friction, tangent direction, surface slip

### collision callback
**Meaning:** A user-provided function that is called when two colliders begin or end overlapping; used for gameplay events.
**Usage:** "The OnCollisionEnter callback spawns particle effects at the contact point; the designer adds sound and VFX."
**Related:** event system, begin overlap, end overlap, contact point, gameplay trigger

### trigger volume
**Meaning:** A collider that detects overlaps but does not produce physical collision response; used for volumes like triggers, volumes, or zones.
**Usage:** "The trigger volume at the checkpoint; when the player enters, the game saves the progress."
**Related:** overlap detection, non-physical, event zone, volume activator

### physics solver iteration
**Meaning:** The number of iterations the physics engine runs to solve contact constraints; more iterations increase accuracy but cost more CPU.
**Usage:** "We increased the solver iteration count to 10; the stack of boxes now stabilizes without jitter."
**Related:** constraint solver, iteration count, stability, performance trade-off

### split impulse
**Meaning:** A technique that separates the tangential and normal impulse calculations to prevent friction from affecting penetration resolution.
**Usage:** "Split impulse ensures that friction doesn't push the object out of the surface during fast sliding."
**Related:** normal impulse, tangential impulse, friction, penetration resolution

### warmstarting
**Meaning:** Reusing previous frame's constraint impulses as initial guesses for the current frame's solver; improves performance and stability.
**Usage:** "Warmstarting the solver from the previous frame's impulses; the stack of boxes is more stable."
**Related:** solver performance, constraint solver, history, stability

### max contacts
**Meaning:** The maximum number of contact points to generate for a single collider pair; prevents infinite loops on complex shapes.
**Usage:** "Max contacts set to 4; complex polyhedra generate up to 4 contact points per pair."
**Related:** contact manifold, complex shapes, collision detection, performance

### collision filter data
**Meaning:** Data that determines whether two colliders should interact; includes mask bits and group indices.
**Usage:** "The filter data mask=1 and group=0 ensures the player only collides with environment, not UI elements."
**Related:** mask, group, category, collision matrix, broadphase rejection

### convex hull
**Meaning:** The simplest convex shape that encloses a set of points; used as collider geometry for complex objects.
**Usage:** "We compute the convex hull of the enemy model; the narrowphase uses it for GJK collision tests."
**Related:** convex shape, point set, GJK, EPA, collision geometry

### concav collision mesh
**Meaning:** A concave collider constructed from multiple convex shapes (e.g., hierarchy of boxes or spheres).
**Usage:** "The concav collision mesh uses a hierarchy of 15 convex hulls; it closely follows the visual geometry without being too expensive."
**Related:** convex hull, convex decomposition, visual mesh, collision performance

### collision pair
**Meaning:** A pair of colliders currently being evaluated for contact during the physics step.
**Usage:** "The broadphase produces a list of potential collision pairs; the narrowphase validates each one."
**Related:** broadphase output, narrowphase input, contact generation, contact manifold

### collision manifold
**Meaning:** The data structure that stores all contact points, normals, and penetration depths for a collider pair.
**Usage:** "The collision manifold contains 2 contact points; the solver applies impulses at both points to resolve the collision."
**Related:** contact points, normals, penetration depths, contact generation, solver

### collision event
**Meaning:** An event fired when two colliders begin or cease overlapping; can carry contact data such as point, normal, and depth.
**Usage:** "The collision event provides the contact point and normal; the gameplay code applies damage or sound effects."
**Related:** begin overlap, end overlap, contact data, gameplay trigger, audio cue

### physics debug drawer
**Meaning:** A visualizer that draws debug lines and shapes representing colliders, contacts, and forces in the scene view.
**Usage:** "The debug drawer draws the collision shapes; we can see where the player is clipping through the floor."
**Related:** debug drawing, contact points, forces, vectors, scene view

### physics prediction
**Meaning:** Extrapolating the future position of a moving collider based on its current velocity and acceleration; used for prediction and targeting.
**Usage:** "Physics prediction estimates the player's position 0.5s ahead; the AI aims at the predicted position."
**Related:** velocity extrapolation, acceleration, aim prediction, leading shot, gameplay AI

### broadphase AABB
**Meaning:** An axis-aligned bounding box used as the primitive for the broadphase culling stage.
**Usage:** "Each dynamic body has an AABB that expands when the object rotates; the broadphase culls static geometry first."
**Related:** AABB, bounding volume, broadphase culling, SAP, grid

### SAP (Sweep and Prune)
**Meaning:** A sweep-and-prune broadphase algorithm that sorts axes independently to efficiently detect overlapping AABBs.
**Usage:** "SAP on the three sorted axes; we remove overlapping pairs before the narrowphase runs."
**Related:** broadphase, AABB, sorted axes, pair removal, pair manager

### grid broadphase
**Meaning:** A spatial partitioning broadphase that divides the world into cells; only objects in the same or adjacent cells are tested.
**Usage:** "Grid broadphase with 10m cells; the scene has 500 objects and each cell has ~5 on average."
**Related:** broadphase, spatial partitioning, cell size, adjacent cells, pair culling

### dbvt (DynamicBoundingVolumeTree)
**Meaning:** A dynamic bounding volume tree that reorganizes as objects move; efficient for scenes with many moving objects.
**Usage:** "DBVT rebalances when objects move more than 0.5m per frame; the broadphase remains efficient during animation."
**Related:** broadphase, bounding volume tree, dynamic, rebalance, performance

### velocity iteration
**Meaning:** The number of iterations the velocity solver runs during each physics step; affects how quickly constraints settle.
**Usage:** "Velocity iteration count of 8; the character's joints settle quickly without bouncing."
**Related:** solver iteration, constraint solver, stability, performance

### position iteration
**Meaning:** The number of iterations the position solver runs during each physics step; affects how accurately positions are constrained.
**Usage:** "Position iteration count of 4; the characters' feet stay planted on the ground during movement."
**Related:** solver iteration, constraint solver, accuracy, performance

### max velocity
**Meaning:** The maximum linear velocity a dynamic body can reach; prevents runaway speeds from accumulating forces.
**Usage:** "Max velocity 10m/s; the player character caps at running speed even with continuous acceleration."
**Related:** force accumulation, drag, terminal velocity, movement clamping

### max angular velocity
**Meaning:** The maximum angular velocity a dynamic body can reach; prevents objects from spinning out of control.
**Usage:** "Max angular velocity 5rad/s; the ragdoll's spinning is capped to prevent unrealistic flailing."
**Related:** angular velocity, torque, damping, simulation stability

### sleep threshold
**Meaning:** A speed threshold below which a dynamic body is put to sleep (deactivated) to save CPU cycles.
**Usage:** "Sleep threshold 0.1m/s; the object automatically sleeps when it comes to rest and wakes when touched."
**Related:** energy, deactivation, activation, CPU savings, stability

### wake up / sleep
**Meaning:** A dynamic body can be put to sleep (deactivated) when it's at rest, and woken up when disturbed.
**Usage:** "The box sleeps when its speed falls below the threshold; the player pushing it wakes it up."
**Related:** sleep threshold, energy, deactivation, activation, CPU optimization

### force accumulation
**Meaning:** Forces (gravity, player input, etc.) are accumulated each frame and applied as impulses during the physics step.
**Usage:** "Force accumulation adds gravity each frame; the resulting impulse moves the character downwards."
**Related:** forces, per-step integration, impulse application, gravity

### torque accumulation
**Meaning:** Torques (rotational forces) are accumulated each frame and applied during the physics step to affect angular velocity.
**Usage:** "Torque accumulation applies the turning input each frame; the character yaws smoothly."
**Related:** rotational force, angular acceleration, turn input, yaw pitch roll

### damping
**Meaning:** A linear or angular damping factor that gradually reduces velocity; prevents infinite acceleration.
**Usage:** "Linear damping 0.1; the player slows down gradually when no input is given, without sudden stops."
**Related:** velocity reduction, friction, drag, settling, stability

### collision skin width
**Meaning:** A small thickness added to colliders to resolve penetrations and avoid identical geometry intersections.
**Usage:** "Collision skin width 0.001f; prevents Z-fighting between adjacent floor tiles."
**Related:** penetration resolution, margin, jitter prevention, skin width

### collision culling
**Meaning:** The process of removing collider pairs that cannot possibly collide based on spatial partitioning or distance checks.
**Usage:** "Broadphase culling removes 95% of pairs; only the remaining 5% enter the narrowphase."
**Related:** broadphase, narrowphase, spatial partitioning, distance check, performance

### destruction (destructible objects)
**Meaning:** Objects that break apart in response to damage, swapping an intact mesh for pieces that simulate as rigid bodies, with rules for what breaks, when and how far.
**Usage:** "Destruction on the pillars is visual only; the AI navmesh doesn't know the cover is gone."
**Related:** fracture, debris, rigid body

### fracture (pre-fractured mesh)
**Meaning:** Splitting a mesh into pieces ahead of time, usually with Voronoi cells, clustered into a hierarchy so damage can release small or large chunks.
**Usage:** "Fracture the wall into 40 pieces in two clusters; 300 pieces tanks the physics when it all breaks."
**Related:** destruction, debris, convex hull

### debris (physics debris)
**Meaning:** Small simulated pieces left by destruction or impacts, kept within a budget by lifetimes, sleeping, merging and despawning out of view.
**Usage:** "Debris sleeps after two seconds and fades after ten, or the physics cost keeps rising through the fight."
**Related:** destruction, sleep threshold, effects cost

### vehicle physics
**Meaning:** Simulating vehicles from a rigid body chassis plus tyre, suspension, engine, gearbox and differential models, usually stepped faster than the main physics tick.
**Usage:** "The car rolls over on every kerb; stiffen the anti-roll bars and lower the centre of mass."
**Related:** rigid body, physics timestep, friction model, raycasts
