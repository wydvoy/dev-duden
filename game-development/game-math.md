# Game Math

Vector, matrix and geometry terms used every day in gameplay code.

### cross product (vector product)
**Meaning:** An operation on two 3D vectors that returns a vector perpendicular to both, with length equal to the area of the parallelogram they span. Used for surface normals, building camera axes, torque and left-or-right tests.
**Usage:** "Take the cross product of two triangle edges to get the face normal, then normalise it."
**Related:** Dot product (inner product), unit vector, basis vectors, normal
**Plain:** A way of combining two directions in 3D to get a third direction pointing straight out from both, which games use to find which way a surface faces.
**Simple:** Two pencils lying flat on a table at an angle; the cross product points straight up from the table.

### unit vector (normalized vector, direction vector)
**Meaning:** A vector with length one, used to represent a pure direction. Normalising divides a vector by its length; zero-length vectors must be guarded against because they have no direction.
**Usage:** "Normalise the input vector first, or diagonal movement is 41 percent faster."
**Related:** Dot product (inner product), cross product, squared distance
**Plain:** An arrow that only tells you a direction, with its length fixed at exactly one, so it says which way but not how far.
**Simple:** A compass needle points north but doesn't tell you how far away north is.

### basis vectors (forward, right and up vectors, local axes)
**Meaning:** The three unit vectors defining an object's local orientation, usually taken from its rotation or transform matrix. Gameplay code uses them to move, aim and test positions relative to the object.
**Usage:** "Multiply the stick input by the camera's forward and right vectors so up always means into the screen."
**Related:** transform (position, rotation, scale), Quaternion, cross product
**Plain:** The three directions that describe how an object is turned: which way is its front, its right side and its top.
**Simple:** Your own front, right hand and head direction, which change when you turn around.

### signed angle (angle between vectors)
**Meaning:** The angle from one direction to another including its sign, so it distinguishes left from right turns. In 2D it comes from atan2 of the cross and dot products; in 3D a reference axis decides the sign.
**Usage:** "Use the signed angle to the target, so the turret knows whether to rotate clockwise or counter-clockwise."
**Related:** Dot product (inner product), cross product, angle wrapping
**Plain:** Not just how far apart two directions are, but also which way you'd turn, left or right, to get from one to the other.
**Simple:** "Turn 30 degrees" is vague; "turn 30 degrees to your left" gets you there.

### vector projection (project on plane, vector rejection)
**Meaning:** Finding the component of a vector along a direction, using the dot product with a unit vector, or removing it to project onto a plane. Used to slide along walls, align movement to slopes and constrain motion.
**Usage:** "Project the velocity onto the wall plane so the player slides along it instead of stopping dead."
**Related:** Dot product (inner product), unit vector, slope handling, reflection vector
**Plain:** Splitting a movement into the part going along a direction or surface and the part going into it, so you can keep one and drop the other.
**Simple:** The shadow of a stick on the floor shows how much of the stick runs along the ground.

### reflection vector (bounce direction)
**Meaning:** The direction of a vector mirrored about a surface normal, computed as v − 2(v·n)n. Used for bouncing projectiles, ricochets and reflection effects, often scaled by a restitution factor.
**Usage:** "Reflect the ball's velocity off the paddle normal and scale it by 0.9 so it loses a bit of energy."
**Related:** Dot product (inner product), unit vector, physics materials (restitution)
**Plain:** The new direction something travels after bouncing off a surface, like light off a mirror.
**Simple:** A pool ball hitting the cushion at an angle leaves at the same angle on the other side.

### move towards (MoveTowards, RotateTowards, step toward target)
**Meaning:** Functions that move a value, position or rotation toward a target by at most a fixed step, stopping exactly at the target without overshooting. Unlike lerp, the rate is constant, so movement is linear and predictable.
**Usage:** "Use MoveTowards with speed times delta time so the door opens at a fixed speed and stops exactly open."
**Related:** linear interpolation (lerp, inverse lerp, remap), delta time, tweening
**Plain:** Moving something toward a goal by at most a set amount each moment, so it travels at a steady pace and stops right on the goal.
**Simple:** Walking toward a friend at a steady pace and stopping exactly in front of them, not past.

### Catmull-Rom spline
**Meaning:** A spline that passes through every control point, with tangents computed from neighbouring points, so designers can place points directly on a path. Common for camera tracks, patrol routes and roads.
**Usage:** "Use a Catmull-Rom spline for the rail camera so it goes exactly through each point the designer clicked."
**Related:** Spline, Bezier Curve, rail camera, spline tools
**Plain:** A smooth curved path that goes exactly through every point you place, filling in the bends between them automatically.
**Simple:** Drawing a smooth line through pins on a board, touching every pin.

### squared distance (sqrMagnitude, length squared)
**Meaning:** Comparing squared lengths instead of lengths to avoid computing a square root, valid because squaring preserves order for non-negative values. Common in range checks and nearest-target searches; compare against the squared radius.
**Usage:** "Compare squared distance against range times range so the proximity check skips the square root."
**Related:** unit vector, Dot product (inner product), spatial partitioning
**Plain:** A shortcut for checking which thing is closer without doing the slower full distance maths, by comparing the squared numbers instead.
**Simple:** To see who is taller you can compare shadows at the same time of day; you never need the actual heights.

### frame-rate-independent smoothing (exponential decay smoothing, damped lerp)
**Meaning:** Smoothing a value toward a target using a factor based on elapsed time, such as 1 − exp(−rate × dt), so the result is the same at any frame rate. A plain lerp with a constant factor runs faster at higher frame rates.
**Usage:** "Swap lerp(a, b, 0.1) for an exponential decay factor so the camera doesn't feel tighter at 144 Hz."
**Related:** linear interpolation (lerp, inverse lerp, remap), camera damping (camera smoothing), delta time
**Plain:** A way to make something glide toward its target at the same pace whether the game runs at 30 or 144 frames per second.
**Simple:** A cup of tea cools at the same speed whether you check it every minute or every second.

### angle wrapping (normalize angle)
**Meaning:** Keeping angles in a fixed range, such as −180 to 180 or 0 to 360 degrees, by adding or subtracting full turns. It prevents spinning the long way round when interpolating and keeps comparisons correct.
**Usage:** "Wrap the delta angle to −180..180 before turning, or the turret spins 350 degrees the wrong way."
**Related:** signed angle, Euler Angles, SLERP
**Plain:** Keeping angle numbers in a set range, so 370 degrees becomes 10, and turning always takes the short way.
**Simple:** A clock showing 1 o'clock instead of 13 o'clock: same time, kept within the dial.

### Manhattan distance (taxicab distance, L1 distance)
**Meaning:** The distance between two points measured as the sum of absolute differences along each axis, as if moving along a grid. It is the usual A* heuristic for four-directional grid movement.
**Usage:** "Use Manhattan distance as the A* heuristic since units can't move diagonally on this grid."
**Related:** A* (A-star), heuristic, pathfinding, Chebyshev distance
**Plain:** Distance counted by moving only along straight grid lines, adding up the steps across and the steps up or down.
**Simple:** Walking city blocks: three blocks east and four north is seven blocks, even if a bird flies five.

### polar coordinates
**Meaning:** A 2D coordinate system that describes a point by its distance from an origin and an angle, converted to x and y with cosine and sine. Used for orbits, radial menus, circular spawning and bullet patterns.
**Usage:** "Spawn the enemies in polar coordinates: same radius, angle step of 360 divided by count."
**Related:** orbit camera, radial menu, angle wrapping
**Plain:** Describing a position by how far it is from a centre point and in which direction, instead of across and up.
**Simple:** "Five steps from the tree, facing the river" instead of a street grid address.

### oscillation with sine (bobbing, pulsing)
**Meaning:** Using a sine wave of time for smooth repeating movement, such as floating pickups or pulsing lights. Giving each object a different phase stops them from moving in step.
**Usage:** "Offset the sine by the coin's x position and you get a wave for free."
**Related:** sine and cosine, easing functions, procedural animation, phase offset
**Plain:** Using a wave to make things move gently back and forth.
**Simple:** A boat rising and sinking on calm water.

### screen wrapping (toroidal space)
**Meaning:** Letting objects that leave one edge return at the opposite one. Distances and collisions must take the shorter way across the edge into account.
**Usage:** "The enemy turns away at the border since it ignores the screen wrapping distance."
**Related:** modulo, camera bounds, out of bounds, distance function
**Plain:** Leave on the right and come back on the left.
**Simple:** Walking round a very small planet.

### jump arc from height and time
**Meaning:** Calculating gravity and launch speed from the wanted jump height and time to the top, so designers set numbers they can imagine. Gravity is 2h divided by t squared, and launch speed is 2h divided by t.
**Usage:** "Set height to three metres and time to 0.4 seconds, and let the code work out gravity."
**Related:** variable jump height, gravity, character metrics, projectile physics
**Plain:** Choosing how high and how long a jump is, and letting maths do the rest.
**Simple:** Saying "land over there" and having the catapult set itself.

### probability over many attempts (at least once chance)
**Meaning:** The chance that something with probability p happens at least once in n tries is 1 minus (1 minus p) to the power n. For a 1 percent drop, 100 tries give only about 63 percent.
**Usage:** "A third of players won't see that 1 percent drop in a hundred kills, add a pity timer."
**Related:** loot table, bad luck protection, weighted random selection, expected value
**Plain:** Working out how likely luck is to come after many tries.
**Simple:** Rolling a die six times doesn't promise a six.

### expected value (average outcome)
**Meaning:** The average result of a random event over many repeats, found by adding each result times its chance. It is used to compare weapons, crits and rewards.
**Usage:** "The crit build has the same expected value, it only feels stronger."
**Related:** damage formula, critical hit, probability over many attempts, balance spreadsheet
**Plain:** What you get on average if you try very often.
**Simple:** Knowing that a coin toss for two euros is worth one euro.

### atan2 (angle from direction)
**Meaning:** A function that returns the angle of a direction from its y and x components, covering the full circle and avoiding division by zero. Mind the argument order, y first in most languages, and the jump between plus and minus 180 degrees.
**Usage:** "Rotate the turret with atan2, then wrap the difference, or it spins the long way round."
**Related:** polar coordinates, angle wrapping, signed angle, trigonometry
**Plain:** A maths function that turns a direction, such as three right and four up, into an angle.
**Simple:** Like reading a compass bearing from the instruction three streets east, four streets north.

### arc-length parameterization (constant speed on a spline)
**Meaning:** Mapping distance travelled to a curve's parameter, usually through a table of sampled lengths, so that objects move along a spline at even speed. It is also needed to space out fences or lamps evenly.
**Usage:** "The camera rushes through the bend; build an arc-length table and move by metres."
**Related:** Catmull-Rom spline, Bezier Curve, rail camera, spline tools
**Plain:** A trick to move along a curved path at a steady speed.
**Simple:** Like putting distance markers on a winding road, so that every kilometre really is a kilometre.

### local space and world space (object space)
**Meaning:** Two ways of giving positions: relative to an object's own origin and axes, or relative to the whole scene. Mixing them up is a frequent bug, for example when a child object is set to world coordinates as if they were local.
**Usage:** "You assigned a world position to the local one, so the hat floats two streets away."
**Related:** transform, local-to-world transform, model-view-projection, basis vectors
**Plain:** Saying where something is from its owner's point of view or from the world's point of view.
**Simple:** The steering wheel is always at the front of the car, but whether that points north or south depends on how you parked.

### plane equation (signed distance to plane)
**Meaning:** A flat surface described by its normal and an offset. Inserting a point gives its signed distance, which tells on which side it lies, and this is the basis of frustum culling, clipping, water levels and portals.
**Usage:** "Six plane tests per bounding sphere and you know whether the object is in view."
**Related:** frustum, surface normal, vector projection, bounding sphere
**Plain:** A formula for a flat surface that tells you how far a point is in front of it or behind it.
**Simple:** Like water level at the pool: the number tells how far above or below the surface you are.

### uniform random point in a circle (square root trick)
**Meaning:** Choosing random points evenly inside a disc by multiplying the disc's radius by the square root of a random number from 0 to 1. Without it points crowd together in the middle, because small rings have less area than large ones.
**Usage:** "All the loot lands in the middle; you forgot the square root on the radius."
**Related:** recoil and spread, polar coordinates, Poisson disk sampling, weighted random selection
**Plain:** A small trick for scattering things evenly in a circle, not bunched in the centre.
**Simple:** Like sprinkling cheese on pizza: the outer ring is bigger, so it needs more of it.

### bell curve randomness (Gaussian random, dice sum)
**Meaning:** Random values that cluster around an average, produced by a Gaussian function or simply by adding several dice. It suits heights, damage and weapon spread better than flat randomness, in which extremes are as common as the middle.
**Usage:** "Roll three dice instead of one for villager height, and giants become rare."
**Related:** input randomness vs output randomness, expected value, pseudo-random distribution, normal distribution
**Plain:** Randomness in which middle values are common and extreme ones rare.
**Simple:** Throw two dice: sevens turn up all the time, double sixes hardly ever.

### dot product (scalar product)
**Meaning:** A single number computed from two vectors that tells how much they point the same way. With unit vectors it is the cosine of the angle between them, so games use it to test whether a target is in front or inside a view cone.
**Usage:** "Check the dot product of the guard's forward and the direction to the player, above 0.7 means he can see you."
**Related:** cross product (vector product), unit vector (normalized vector, direction vector), signed angle (angle between vectors), vector projection (project on plane, vector rejection)
**Plain:** A quick calculation that says whether two directions agree: positive means roughly the same way, zero means at right angles, negative means opposite.
**Simple:** Walking with the wind helps you, walking across it does nothing, walking into it works against you.

### quaternion (rotation quaternion)
**Meaning:** Four numbers that together describe an orientation in 3D. Engines store rotations this way because they combine and blend smoothly and avoid gimbal lock. You rarely edit the numbers by hand and instead use helper functions.
**Usage:** "Don't add to the quaternion's y value, multiply by a rotation around the up axis."
**Related:** Euler angles (pitch, yaw, roll), slerp (spherical linear interpolation), axis-angle rotation, look rotation (look-at)
**Plain:** A way the game remembers which way something is turned, using four numbers that behave well when rotations are mixed.
**Simple:** Like a compressed file of "how this toy is turned": you don't read it yourself, but it opens perfectly every time.

### slerp (spherical linear interpolation)
**Meaning:** Blending between two rotations or directions along the shortest arc at a constant angular speed, with a value from 0 to 1. Used to turn turrets, cameras and characters smoothly instead of snapping.
**Usage:** "Slerp from the current rotation toward the target a little each frame so the turret doesn't snap."
**Related:** quaternion (rotation quaternion), linear interpolation (lerp, inverse lerp, remap), move towards (MoveTowards, RotateTowards, step toward target)
**Plain:** A method for turning something gradually and evenly from one direction to another.
**Simple:** The hand of a clock sweeping steadily from three to five, not jumping there.

### Euler angles (pitch, yaw, roll)
**Meaning:** An orientation written as three angles around the axes, such as tipping up and down, turning left and right and tilting sideways. Easy to read and edit, but the result depends on rotation order and can hit gimbal lock.
**Usage:** "Keep pitch and yaw as your own floats and clamp pitch, reading Euler angles back from the transform gets weird."
**Related:** quaternion (rotation quaternion), rotation order (XYZ order), axis-angle rotation
**Plain:** Describing how something is turned with three simple angles: nod, turn and tilt.
**Simple:** Your head can nod yes, shake no and lean toward a shoulder. Three amounts describe how you're holding it.

### modulo (remainder, wrap index)
**Meaning:** The operation that gives what is left after division, used to loop menu selections, cycle weapons and repeat tile patterns. In several languages it returns a negative result for negative input, so wrapping backwards needs an extra step.
**Usage:** "Scrolling left from slot zero crashes, use (i - 1 + count) % count."
**Related:** angle wrapping (normalize angle), screen wrapping (toroidal space), ping-pong value (triangle wave)
**Plain:** The leftover after dividing, handy for counting that jumps back to the start when it reaches the end.
**Simple:** Fifteen hours after nine in the morning the clock shows twelve, because it starts over every twelve hours.

### trigonometry in games (sine, cosine, tangent)
**Meaning:** The math that links angles and lengths. Games use cosine and sine to turn an angle into a direction, for circular motion and for bobbing, and inverse functions such as atan2 to turn a direction back into an angle.
**Usage:** "Spawn the enemies in a ring: cos for x, sin for z, times the radius."
**Related:** atan2 (angle from direction), degrees and radians, polar coordinates, oscillation with sine (bobbing, pulsing)
**Plain:** The school math of triangles, which games use to work out directions and circles from angles.
**Simple:** Knowing which way and how far you walk, it tells you how far east and how far north you ended up.

### degrees and radians
**Meaning:** Two units for angles: a full turn is 360 degrees or 2π radians. Editors usually show degrees while most math functions expect radians, so passing one as the other gives wildly wrong rotations.
**Usage:** "It's spinning like crazy because you passed 90 into sin without converting to radians."
**Related:** trigonometry in games (sine, cosine, tangent), Euler angles (pitch, yaw, roll), angle wrapping (normalize angle)
**Plain:** Two different ways of measuring a turn. Mixing them up makes things in the game point or spin the wrong way.
**Simple:** Like reading a recipe's cups as liters: the number looks fine, but the result is completely off.

### vector addition and subtraction
**Meaning:** Adding vectors combines movements, such as a position plus a velocity step. Subtracting one position from another, target minus self, gives the arrow from here to there, whose length is the distance.
**Usage:** "Direction to the player is player position minus enemy position, then normalize it."
**Related:** vector (Vector2, Vector3), unit vector (normalized vector, direction vector), vector length (magnitude)
**Plain:** Adding arrows moves things, and subtracting two places tells you which way and how far it is from one to the other.
**Simple:** Three steps east then four north leaves you at one spot. Comparing that spot with your start gives the way back.

### vector length (magnitude)
**Meaning:** The size of a vector, found with the Pythagorean theorem over its parts. For a velocity it is the speed and for a difference of positions it is the distance. Diagonal input needs limiting or the character moves faster.
**Usage:** "Clamp the input vector to length one, otherwise walking diagonally is about 40 percent faster."
**Related:** unit vector (normalized vector, direction vector), squared distance (sqrMagnitude, length squared), Euclidean distance
**Plain:** How long an arrow is, which in a game can mean how fast something goes or how far away it is.
**Simple:** Walk three meters right and four meters forward, and a straight string back to the start measures five meters.

### distance check (range check)
**Meaning:** Testing whether two objects are within a given range, for aggro, interaction prompts or explosion damage. Comparing squared values avoids a square root, and large numbers of checks are narrowed with spatial partitioning first.
**Usage:** "Only show the talk prompt if the range check passes and you're facing the NPC."
**Related:** squared distance (sqrMagnitude, length squared), circle and sphere overlap test, dot product (scalar product)
**Plain:** The game asking whether something is close enough for something to happen.
**Simple:** A dog on a leash can only reach the treat if it lies within the leash's length.

### Euclidean distance
**Meaning:** The straight-line distance between two points, the square root of the summed squared differences. It suits free movement and circular ranges, but as a pathfinding estimate it is lower than needed on grids that restrict movement.
**Usage:** "Use Euclidean distance for the blast radius, but not as the heuristic on a four-way grid."
**Related:** Manhattan distance (taxicab distance, L1 distance), Chebyshev distance (king's move distance), squared distance (sqrMagnitude, length squared)
**Plain:** The distance in a straight line, as if nothing were in the way.
**Simple:** The length of a string pulled tight between two pins on a map.

### Chebyshev distance (king's move distance)
**Meaning:** Grid distance equal to the larger of the horizontal and vertical differences, which is the number of steps when diagonal moves cost the same as straight ones. Used for square attack ranges and eight-way tile movement.
**Usage:** "Diagonals are free in our tactics grid, so range is just Chebyshev distance."
**Related:** Manhattan distance (taxicab distance, L1 distance), Euclidean distance, world to grid conversion (cell coordinates)
**Plain:** Counting squares on a grid when a diagonal step counts the same as a step sideways.
**Simple:** A chess king three squares right and two up needs only three moves, because diagonal steps cover both at once.

### matrix (4x4 transform matrix)
**Meaning:** A grid of sixteen numbers that stores an object's rotation, scale and position in one form. Multiplying a point by it moves the point from one space to another, and chained matrices express parent and child relationships.
**Usage:** "The weapon's world matrix is the hand bone's matrix times the weapon's local offset."
**Related:** matrix multiplication order, homogeneous coordinates (w component), local-to-world transform (TransformPoint, InverseTransformPoint)
**Plain:** A small table of numbers that holds where something is, how it is turned and how big it is.
**Simple:** A single instruction card saying "enlarge, turn, then carry it over there", which you can apply to every corner of a model.

### matrix multiplication order
**Meaning:** Multiplying transform matrices in a different order gives a different result: rotating then moving spins an object in place, while moving then rotating swings it around the origin. Written order also depends on the library's row or column vector convention.
**Usage:** "The moon orbits the wrong center, you've got the translation and rotation multiplied the wrong way round."
**Related:** matrix (4x4 transform matrix), rotation order (XYZ order), local space and world space (object space)
**Plain:** With turning and moving, it matters which you do first.
**Simple:** Walk ten steps then turn left, or turn left then walk ten steps: you end up in different spots.

### homogeneous coordinates (w component)
**Meaning:** Adding a fourth value, w, to 3D points so that a single 4x4 matrix can translate them and apply perspective. Positions use w equal to 1, directions use 0 so translation ignores them, and projection divides by w.
**Usage:** "Set w to zero when you transform the normal, or the object's position gets added to it."
**Related:** matrix (4x4 transform matrix), projection matrix, triangle normal (winding-based normal)
**Plain:** An extra number attached to a point that lets one kind of calculation handle moving and depth at once.
**Simple:** A luggage tag that says whether something is a place, which moves when the map is shifted, or only a direction, which doesn't.

### local-to-world transform (TransformPoint, InverseTransformPoint)
**Meaning:** Converting a point from an object's own coordinates into world coordinates, or back with the inverse. Unity calls these TransformPoint and InverseTransformPoint. They answer questions such as where the gun muzzle is, or whether a hit came from behind.
**Usage:** "Run the hit position through InverseTransformPoint, a negative z means you were hit from behind."
**Related:** local space and world space (object space), matrix (4x4 transform matrix), basis vectors (forward, right and up vectors, local axes)
**Plain:** Translating between "two steps in front of me" and an exact spot on the world map.
**Simple:** "The salt is to your left" only tells a spot in the kitchen once you know where you stand and which way you face.

### left-handed vs right-handed coordinates (handedness)
**Meaning:** Two mirror-image arrangements of the X, Y and Z axes. Engines and tools differ: Unity and Unreal are left-handed, Godot and Blender right-handed, and they also disagree on which axis is up, so imports may need converting.
**Usage:** "The model came in mirrored, check the handedness and up axis in the export settings."
**Related:** basis vectors (forward, right and up vectors, local axes), cross product (vector product), triangle normal (winding-based normal)
**Plain:** Programs disagree about which way the three directions in 3D point, so a model can arrive flipped or lying down.
**Simple:** Your left and right gloves have the same parts, but one is the mirror image of the other.

### look rotation (look-at)
**Meaning:** Building a rotation that points an object's forward axis at a target, using an up direction to fix the roll. It fails or flips when the target direction is zero or nearly parallel to up.
**Usage:** "Flatten the direction on y before the look rotation, or the NPC leans back to stare at you."
**Related:** quaternion (rotation quaternion), slerp (spherical linear interpolation), basis vectors (forward, right and up vectors, local axes)
**Plain:** Turning something so it faces a chosen point.
**Simple:** A sunflower turning toward the sun while keeping its stem the right way up.

### axis-angle rotation
**Meaning:** Describing a rotation as one axis direction plus how far to turn around it. It is a natural way to spin wheels, open doors or rotate an orbit, and converts directly into a quaternion.
**Usage:** "Rotate the door 90 degrees around the hinge axis instead of fiddling with Euler values."
**Related:** quaternion (rotation quaternion), Rodrigues rotation formula, Euler angles (pitch, yaw, roll)
**Plain:** Saying what line something spins around and how much it turns.
**Simple:** A spinning globe: the rod through the middle is the axis, and you say how far you pushed it around.

### Rodrigues rotation formula
**Meaning:** A formula that rotates a vector around any unit axis by an angle using a cosine term, a cross product and a dot product. It is handy in shaders or custom code where building a matrix or quaternion is unnecessary.
**Usage:** "In the grass shader, bend each blade's vertex with Rodrigues around the wind's side axis."
**Related:** axis-angle rotation, cross product (vector product), dot product (scalar product)
**Plain:** A recipe for working out where a point ends up after being swung around a tilted line.
**Simple:** It tells you where the tip of a flag on a slanted pole lands after you twist the pole a bit.

### rotation order (XYZ order)
**Meaning:** The sequence in which the three Euler rotations are applied. The same three numbers give different orientations in different orders, so tools exchanging animation or code rebuilding rotations must agree on it.
**Usage:** "The camera tilts sideways when you look around because pitch and yaw are applied in the wrong order."
**Related:** Euler angles (pitch, yaw, roll), matrix multiplication order, quaternion (rotation quaternion)
**Plain:** Which of the three turns happens first, which changes the final pose.
**Simple:** Tip a book forward then spin it, and it lies differently from spinning it first and then tipping it.

### Bezier curve (control points)
**Meaning:** A smooth curve defined by end points and control points that pull it toward them without usually being touched. A value from 0 to 1 walks along it. Games use cubic ones for paths, thrown arcs and animation easing.
**Usage:** "Fly the coins to the counter along a Bezier curve with the control point off to the side."
**Related:** Hermite spline (cubic Hermite), Catmull-Rom spline, spline (game spline), Bezier tangent (curve direction)
**Plain:** A curve you shape by dragging handles, like in a drawing program.
**Simple:** A flexible ruler fixed at both ends, bent by pulling two strings attached to points off to the side.

### Hermite spline (cubic Hermite)
**Meaning:** A curve where each segment is set by its two end values and the slope at each end. Animation curve editors commonly work this way, so keyframe tangents control how values ease in and out.
**Usage:** "Flatten the tangent on the last key, the Hermite segment is overshooting the target."
**Related:** Bezier curve (control points), Catmull-Rom spline, easing functions (ease-in, ease-out, Penner easing)
**Plain:** A smooth line defined by the points it goes through and the direction it is heading at each of them.
**Simple:** Planning a drive by saying where you start and end, and which way the car faces at both places.

### B-spline
**Meaning:** A smooth piecewise curve shaped by a series of control points that it generally only approaches. Moving one point changes just the nearby section, and the cubic form keeps curvature continuous, which suits smooth camera and road shapes.
**Usage:** "Use a B-spline for the camera rail, it irons out the little jerks in my points."
**Related:** spline (game spline), Bezier curve (control points), Catmull-Rom spline
**Plain:** A very smooth curve that drifts near your chosen points instead of hitting each one.
**Simple:** A runner weaving past flags cuts close to each one without touching it, keeping a smooth path.

### spline (game spline)
**Meaning:** A smooth curve built from joined segments and placed with editable points, used for roads, rivers, rails, patrol routes and camera paths. Objects or meshes are placed along it by distance.
**Usage:** "Drop a spline for the fence and let the tool place a post every two meters."
**Related:** Catmull-Rom spline, Bezier curve (control points), arc-length parameterization (constant speed on a spline), Frenet frame (parallel transport frame)
**Plain:** A bendy line you draw in the game world so roads, rides or cameras can follow it.
**Simple:** Laying a garden hose in a curve and then placing stepping stones along it.

### Frenet frame (parallel transport frame)
**Meaning:** A set of forward, side and up axes at each point of a curve, used to orient pipes, tracks and ribbons. The Frenet frame can flip where curvature vanishes, so games often carry the previous frame along instead, which is parallel transport.
**Usage:** "The pipe mesh twists at the inflection, switch from Frenet to parallel transport."
**Related:** spline (game spline), basis vectors (forward, right and up vectors, local axes), look rotation (look-at)
**Plain:** A way to keep track of which way is up and sideways while moving along a curve, so shapes don't twist.
**Simple:** Carrying a full cup along a winding path and turning it only as much as the path forces you to.

### bilinear interpolation
**Meaning:** Estimating a value inside a grid cell by blending its four corners, first along one axis and then the other. Games use it to read smooth heights from a heightmap and colors from textures between pixels.
**Usage:** "Sample the heightmap bilinearly, otherwise the character climbs little stairs."
**Related:** linear interpolation (lerp, inverse lerp, remap), trilinear interpolation, texture filtering
**Plain:** Guessing a value between four known points by mixing them according to how close you are to each.
**Simple:** With a thermometer in each corner of a room, the middle is about the average of all four.

### trilinear interpolation
**Meaning:** Blending the eight corners of a 3D cell, as two bilinear blends followed by a third. It samples volume data such as fog or voxel densities, and in texture filtering it also blends between two mipmap levels.
**Usage:** "The light probe grid needs trilinear blending, right now the color pops when you cross a cell."
**Related:** bilinear interpolation, linear interpolation (lerp, inverse lerp, remap), mipmap
**Plain:** Mixing values from the eight corners of a box to get a smooth value anywhere inside.
**Simple:** Judging the temperature somewhere in a room from thermometers in all four floor corners and all four ceiling corners.

### ping-pong value (triangle wave)
**Meaning:** A number that climbs to a limit, falls back to zero and repeats, usually derived from time. It drives back-and-forth platforms, blinking and patrols at constant speed, unlike a sine wave, which slows at the ends.
**Usage:** "Drive the platform with a ping-pong of time over its track length."
**Related:** oscillation with sine (bobbing, pulsing), modulo (remainder, wrap index), linear interpolation (lerp, inverse lerp, remap)
**Plain:** A counter that goes up, then down, then up again between two limits.
**Simple:** A swimmer doing laps at a steady pace, touching one wall and heading straight back to the other.

### clamp function (min max limit)
**Meaning:** A function that returns a value unchanged if it lies within a range and the nearest limit if not. Used to keep health between zero and maximum, restrict camera pitch and stop objects leaving the level.
**Usage:** "Clamp health after healing, players are stacking potions past the max."
**Related:** linear interpolation (lerp, inverse lerp, remap), sign function (sign), vector length (magnitude)
**Plain:** A rule that stops a number from going below a minimum or above a maximum.
**Simple:** A volume knob stops at zero and at full, however hard you keep turning.

### sign function (sign)
**Meaning:** A function that reduces a number to -1, 0 or 1 according to whether it is negative, zero or positive. Used for facing direction, which way to turn and flipping sprites. Unity's Mathf.Sign returns 1 for zero, so check.
**Usage:** "Flip the sprite with the sign of the x velocity, but ignore zero so it keeps its last facing."
**Related:** clamp function (min max limit), dot product (scalar product), signed angle (angle between vectors)
**Plain:** Keeping only whether a number points forward, backward or nowhere, and dropping how big it is.
**Simple:** Asking only whether your bank balance is in credit, empty or overdrawn, not by how much.

### floor, ceil and round (snapping to integers)
**Meaning:** Floor rounds down, ceil rounds up and round goes to the nearest whole number. Converting by simple truncation moves toward zero, which puts negative positions in the wrong tile, so use floor for grid lookups.
**Usage:** "Tiles left of the origin are off by one because you cast to int instead of using floor."
**Related:** world to grid conversion (cell coordinates), grid snapping (snap to grid), floating-point error (rounding error)
**Plain:** Three ways to turn a number with decimals into a whole number: down, up or to the closest.
**Simple:** For 2.6 buses of passengers you need ceil: three buses. Floor would leave people behind.

### grid snapping (snap to grid)
**Meaning:** Moving a position to the nearest grid point by dividing by the cell size, rounding and multiplying back. Used in building systems and level editors so pieces line up without gaps.
**Usage:** "Snap walls to a one meter grid and rotation to 90 degrees, then they always connect."
**Related:** world to grid conversion (cell coordinates), floor, ceil and round (snapping to integers), modular level design
**Plain:** Things jump to the nearest neat spot so they line up perfectly.
**Simple:** A peg board: you can only hang the hook in a hole, never between two.

### world to grid conversion (cell coordinates)
**Meaning:** Finding which tile a world position falls in: subtract the grid's origin, divide by the cell size and floor each axis. The reverse multiplies back and usually adds half a cell to get the center.
**Usage:** "Convert the click to a cell first, then place the tower at the cell's center."
**Related:** floor, ceil and round (snapping to integers), grid snapping (snap to grid), isometric coordinate conversion
**Plain:** Working out which square of the game board a point is standing on.
**Simple:** On a street map, turning "this exact spot" into "square C4".

### cube coordinates (axial hex coordinates)
**Meaning:** A system that addresses hexagons with three values that always sum to zero, or just two of them in axial form. Neighbors, distance, rotation and lines become simple arithmetic, unlike offset row and column layouts.
**Usage:** "Store hexes as axial and derive the third value, distance is then trivial."
**Related:** world to grid conversion (cell coordinates), wargame, Chebyshev distance (king's move distance)
**Plain:** A clever way of numbering six-sided tiles so the game can easily count steps between them.
**Simple:** On a honeycomb there are three street directions instead of two, so each cell gets three matching house numbers.

### isometric coordinate conversion
**Meaning:** Mapping between square tile coordinates and the diamond layout on screen. Screen x depends on column minus row, and screen y on column plus row, scaled by half the tile size. Clicking a tile needs the inverse.
**Usage:** "The cursor highlights the neighbor tile, the inverse isometric conversion is missing the sprite offset."
**Related:** world to grid conversion (cell coordinates), orthographic projection, side-scroller and top-down view (2D perspectives)
**Plain:** The math that links a slanted, diamond-shaped map on screen to the simple square grid behind it.
**Simple:** Turn a checkerboard 45 degrees and squash it: the game must still know which square your finger is on.

### floating-point error (rounding error)
**Meaning:** The small inaccuracy from storing decimals in a limited number of binary digits. In games it builds up in timers and positions, makes exact equality tests fail and leaves results slightly different across hardware or compilers.
**Usage:** "The door never opens because the weight is 0.9999999 and you check for exactly one."
**Related:** epsilon comparison (approximately equal), large coordinate jitter (floating-point precision loss), fixed-point numbers (fixed-point math)
**Plain:** Computers store most decimal numbers only approximately, so tiny mistakes creep in.
**Simple:** Write a third as 0.333 and add it three times: you get 0.999, not one.

### epsilon comparison (approximately equal)
**Meaning:** Treating two decimals as equal when they differ by less than a small tolerance. The tolerance must fit the scale of the values, often relative for large numbers, and arrival checks usually use a distance threshold.
**Usage:** "Don't wait for the position to equal the target, check if it's within a centimeter."
**Related:** floating-point error (rounding error), distance check (range check), move towards (MoveTowards, RotateTowards, step toward target)
**Plain:** Calling two numbers the same if they are close enough.
**Simple:** A shelf that measures 80.001 centimeters still counts as the 80 you asked for.

### large coordinate jitter (floating-point precision loss)
**Meaning:** Shaking vertices, cameras and physics far from the world origin, because 32-bit floats get coarser as numbers grow. Common fixes are shifting the world back toward the origin, camera-relative rendering or double precision positions.
**Usage:** "Ten kilometers out the hands start trembling, we need origin shifting."
**Related:** floating-point error (rounding error), space sim (space simulator), level streaming
**Plain:** Very far from the center of a game world, things start to wobble because positions can't be stored finely enough.
**Simple:** A ruler whose marks get further apart the further you go, so things can only sit on a mark and hop between them.

### fixed-point numbers (fixed-point math)
**Meaning:** Decimals stored as integers with an implied scale, such as 1000 meaning 1.000. Integer math gives identical results on every machine, which deterministic lockstep and replays rely on, at the cost of limited range and extra care with overflow.
**Usage:** "The lockstep RTS desyncs between CPUs, move the simulation to fixed-point."
**Related:** floating-point error (rounding error), deterministic lockstep, epsilon comparison (approximately equal)
**Plain:** Counting in tiny whole units so every computer gets exactly the same answer.
**Simple:** Keeping money as whole cents instead of fractions of a dollar, so everyone's totals match.

### NaN (not a number)
**Meaning:** A special floating-point value from undefined math such as zero divided by zero. In a game it spreads through every calculation it touches and can make objects vanish or physics explode. It is never equal to itself.
**Usage:** "The player disappeared because a NaN got into the velocity, log where it first shows up."
**Related:** division by zero in game code (zero-length normalize), floating-point error (rounding error), vector length (magnitude)
**Plain:** A broken result the computer produces for impossible sums. Anything calculated with it is broken too.
**Simple:** One spoiled egg in the batter ruins every pancake made from that bowl.

### division by zero in game code (zero-length normalize)
**Meaning:** Dividing by a distance, duration or count that happens to be zero, for example normalizing the direction between two objects at the same spot. It yields infinity, NaN or an error, so check the divisor or use a safe normalize.
**Usage:** "Skip the knockback direction if the length is near zero, enemies can spawn right on top of you."
**Related:** NaN (not a number), unit vector (normalized vector, direction vector), epsilon comparison (approximately equal)
**Plain:** A calculation that breaks because something it divides by turned out to be zero.
**Simple:** Asking which way your friend is when you are standing on exactly the same spot has no answer.

### point in polygon test
**Meaning:** Checking whether a position lies inside a shape, often by casting a line from the point and counting how many edges it crosses: an odd number means inside. Used for zones, selection lassos and territory.
**Usage:** "Run a point in polygon test to see if the click landed inside the province border."
**Related:** point in triangle test, line intersection (segment intersection), convex and concave shapes
**Plain:** Finding out whether a spot is inside an outline or outside it.
**Simple:** From inside a fenced garden, walking straight out crosses the fence an odd number of times.

### point in triangle test
**Meaning:** Checking whether a point lies inside a triangle, by testing that it is on the same side of all three edges or by computing barycentric coordinates. Used to find which navmesh or collision triangle a position is over.
**Usage:** "Project onto the ground plane, then do the triangle test to find which navmesh polygon he's on."
**Related:** barycentric coordinates, point in polygon test, navmesh
**Plain:** Checking whether a dot is inside a three-sided shape.
**Simple:** Walk around the triangle's edges: if the dot stays on your left the whole way, it is inside.

### closest point on a line segment
**Meaning:** The nearest spot on a finite line to a given position: project the position onto the line and clamp the result between the ends. Used for ropes, paths, wall sliding and distance to a capsule.
**Usage:** "Get the closest point on the segment and play the river sound from there."
**Related:** vector projection (project on plane, vector rejection), clamp function (min max limit), dot product (scalar product)
**Plain:** Finding the spot on a straight stretch that is nearest to where you are.
**Simple:** Standing in a field next to a fence, the shortest way to it is straight across, or to the end post if you're past it.

### line intersection (segment intersection)
**Meaning:** Calculating whether and where two lines or segments cross, usually with 2D cross products. Parallel lines need handling, and for segments both crossing parameters must lie between 0 and 1.
**Usage:** "Use segment intersection to check whether the new road crosses an existing one."
**Related:** cross product (vector product), point in polygon test, closest point on a line segment
**Plain:** Working out if two lines cross each other, and at which spot.
**Simple:** Two paths drawn on a map either meet somewhere or they don't, and a path that ends early never reaches the other.

### ray-sphere intersection
**Meaning:** Solving where a ray meets a sphere, which gives zero, one or two distances along the ray. It is a cheap first test for picking and bullets before checking detailed geometry.
**Usage:** "Test the bounding spheres first, only do triangles for the ones the ray actually hits."
**Related:** raycast, quadratic equation in games (time to target), ray-triangle intersection (Möller-Trumbore)
**Plain:** Working out whether a straight shot hits a ball, and where it first touches.
**Simple:** A laser pointer can miss a beach ball, just graze it, or go in one side and out the other.

### ray-plane intersection (mouse to ground)
**Meaning:** Finding where a ray crosses a flat plane by dividing the ray's distance to the plane by how directly it approaches it. Casting from the camera through the cursor gives the ground spot for click-to-move or building placement.
**Usage:** "No need for physics, intersect the mouse ray with the ground plane at y zero."
**Related:** plane equation (signed distance to plane), raycast, screen to world conversion
**Plain:** Working out which spot on the floor your mouse pointer is pointing at.
**Simple:** Shine a flashlight from your eye through a point on a window: where the beam hits the floor is the spot you meant.

### ray-triangle intersection (Möller-Trumbore)
**Meaning:** Testing whether a ray hits a triangle and at what distance. The Möller-Trumbore algorithm does it directly from the three vertices, returning barycentric coordinates that can be used to look up texture coordinates or normals.
**Usage:** "Use Möller-Trumbore on the hit mesh so the bullet decal lands at the right UV."
**Related:** barycentric coordinates, ray-sphere intersection, bounding volume hierarchy (BVH)
**Plain:** The calculation for whether a straight line hits one of the small triangles that 3D models are made of.
**Simple:** Checking whether a thrown dart goes through a triangular flag, and exactly where on the flag.

### circle and sphere overlap test
**Meaning:** Two circles or spheres overlap if the distance between their centers is less than the sum of their radii. Comparing squared values makes it very cheap, so it is common for hit detection and broad checks.
**Usage:** "Bullets and enemies are just circles, overlap if distance squared is under radius sum squared."
**Related:** squared distance (sqrMagnitude, length squared), distance check (range check), collision detection
**Plain:** A quick way to tell whether two round things are touching.
**Simple:** Two plates on a table touch once their middles are closer than one plate's half-width plus the other's.

### triangle normal (winding-based normal)
**Meaning:** The direction a triangle faces, from the cross product of two of its edges, normalized. The order of the vertices decides which side it points to, which also controls backface culling and lighting.
**Usage:** "The generated floor is invisible from above, your winding is backwards so the normal points down."
**Related:** cross product (vector product), backface culling, left-handed vs right-handed coordinates (handedness)
**Plain:** An arrow sticking straight out of a flat triangle that says which side is its front.
**Simple:** A coin lying on a table has a heads side up: the arrow points out of whichever side counts as the front.

### random direction (point on unit sphere)
**Meaning:** Picking a direction in 3D with every direction equally likely. Random pitch and yaw angles cluster at the poles, so use a uniform height value with a random angle, or an engine helper.
**Usage:** "The debris bunches up at the top and bottom, don't pick two random angles for the direction."
**Related:** uniform random point in a circle (square root trick), golden angle (Fibonacci sphere), unit vector (normalized vector, direction vector)
**Plain:** Choosing a random way to point in space without favoring any side.
**Simple:** Dots sprinkled fairly over a whole orange should not crowd around the stem and the bottom.

### weighted average (weighted mean)
**Meaning:** An average where each value counts in proportion to its weight: sum value times weight, then divide by the total weight. Games use it for blending animations, skinning vertices to bones and combining steering forces.
**Usage:** "Weight the camera target toward the player, say three to one over the boss."
**Related:** linear interpolation (lerp, inverse lerp, remap), skinning, animation blending
**Plain:** An average where some things matter more than others.
**Simple:** A paint mix with three scoops of blue and one of white ends up much closer to blue.

### low-discrepancy sequence (Halton, Sobol)
**Meaning:** A deterministic series of points that fills space more evenly than independent random samples. Renderers use Halton or Sobol sequences for camera jitter in temporal antialiasing and for sampling light, reducing noise for the same sample count.
**Usage:** "Use a Halton sequence for the TAA jitter, pure random leaves the edges shimmering."
**Related:** stratified sampling (jittered grid), temporal antialiasing (TAA), golden angle (Fibonacci sphere)
**Plain:** A list of positions that looks random but spreads out evenly without clumps or big gaps.
**Simple:** Planting seeds so each new one goes into the emptiest patch, instead of just throwing handfuls.

### golden angle (Fibonacci sphere)
**Meaning:** An angle of about 137.5 degrees. Turning by it for each successive point while the radius grows with the square root of the index spreads points evenly on a disc, and combined with evenly spaced heights it covers a sphere, known as a Fibonacci sphere.
**Usage:** "Lay out the orbiting shards with the golden angle, no lines and no clumps at any count."
**Related:** low-discrepancy sequence (Halton, Sobol), random direction (point on unit sphere), polar coordinates
**Plain:** A special turning step that places dots around a circle or ball so they never bunch up.
**Simple:** Sunflower seeds: each grows a fixed twist from the last, filling the flower head neatly.

### derivative and velocity (rate of change)
**Meaning:** Velocity is how fast position changes and acceleration how fast velocity changes. Games run this forward each step, adding acceleration to velocity and velocity to position, each times the time step, and estimate speed from the difference between frames.
**Usage:** "Estimate the platform's velocity from its last position and add it to the player when they jump off."
**Related:** delta time (dt, frame time step), jump arc from height and time, integration
**Plain:** Speed says how quickly your place changes, and acceleration says how quickly your speed changes.
**Simple:** In a car, the speedometer shows how fast distance grows, and pressing the pedal makes the speedometer climb.

### quadratic equation in games (time to target)
**Meaning:** Projectile height under gravity and interception of a moving target both lead to quadratic equations. Solving one gives the time of impact, and a negative discriminant means the shot can never reach it.
**Usage:** "Solve the quadratic for intercept time, then the turret aims where the ship will be."
**Related:** jump arc from height and time, ray-sphere intersection, derivative and velocity (rate of change)
**Plain:** A school equation that games use to work out when a thrown or fired object will get somewhere.
**Simple:** A ball tossed up passes a high window twice, once rising and once falling, or never if thrown too weakly.

### spring equation (stiffness and damping)
**Meaning:** Acceleration equal to stiffness times the offset from a target, minus damping times velocity. Low damping bounces, critical damping arrives without overshoot. Large stiffness with big timesteps can become unstable.
**Usage:** "Give the health bar a spring with a bit less than critical damping so it wobbles once."
**Related:** smooth damp (critically damped spring), derivative and velocity (rate of change), accumulator (timestep accumulator)
**Plain:** A formula that makes things pull toward a spot and settle there, with more or less bouncing.
**Simple:** A screen door on a spring: a stronger spring shuts it faster, and more cushioning stops it banging back and forth.

### convex and concave shapes
**Meaning:** A convex shape has no dents: any line between two inside points stays inside. Collision and many geometry tests are much simpler for convex shapes, so concave objects are split into convex parts or limited to static mesh colliders.
**Usage:** "A moving concave collider won't work here, decompose the chair into a few convex hulls."
**Related:** collision detection, point in polygon test, convex hull
**Plain:** A convex shape bulges outward everywhere, like a ball. A concave one has a hollow, like a cup.
**Simple:** A rubber band stretched around a star skips over the dents, but around a square it touches every side.

### Bezier tangent (curve direction)
**Meaning:** The derivative of a Bezier curve at a point, which gives the direction of travel. It is used to face objects along a path and to build road edges. It can be zero where a control point sits on an end point.
**Usage:** "Rotate the cart to the tangent, not toward the next point, and it'll stop twitching."
**Related:** Bezier curve (control points), look rotation (look-at), Frenet frame (parallel transport frame)
**Plain:** The way a curved path is heading at one particular spot.
**Simple:** If you let go of a toy swung along a curved track, it would carry on in the direction it pointed right then.

### stratified sampling (jittered grid)
**Meaning:** Dividing an area into cells and taking one random sample in each. Coverage is far more even than pure randomness while still irregular, which suits placing vegetation and sampling in rendering.
**Usage:** "Scatter the trees on a jittered grid so there are no bald patches or stacked trunks."
**Related:** low-discrepancy sequence (Halton, Sobol), Poisson disk sampling, procedural generation
**Plain:** Splitting a space into boxes and putting one random dot in each, so dots are spread out but not in rigid rows.
**Simple:** Asking each table in a room to pick one person, instead of drawing names that might all come from one table.

### solid angle (steradian)
**Meaning:** The 3D counterpart of an angle: how large something appears from a point, measured in steradians, with 4π covering all directions. Lighting uses it for area lights, sampling and how much light a surface receives.
**Usage:** "A far-off lamp covers a tiny solid angle, so sample it directly instead of hoping random rays find it."
**Related:** light transport, importance sampling, inverse square law
**Plain:** How much of your whole surrounding view an object takes up.
**Simple:** A coin held to your eye blocks a large part of your view, while the same coin across the room covers almost nothing.
