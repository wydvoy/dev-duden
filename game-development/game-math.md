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
