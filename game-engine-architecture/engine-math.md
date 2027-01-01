# Engine math

Vectors, matrices and other math inside an engine.

### vector (Vector2, Vector3)
**Meaning:** A small group of numbers, two for 2D or three for 3D, that describes a position, a direction or a velocity in the game world. Engines provide vector types with operations for adding, scaling, measuring length and comparing directions.
**Usage:** "Multiply the direction vector by speed and delta time and add it to the position."
**Related:** scalar, normalization (unit vector), dot product, transform (position, rotation, scale)
**Plain:** A few numbers that together say where something is, or which way and how far it goes.
**Simple:** Directions such as "three steps east and two steps north": two numbers that together point you somewhere.

### scalar
**Meaning:** A single number with no direction, such as speed, mass, health or a scale factor. Multiplying a vector by a scalar changes its length, and a negative one also flips it the opposite way.
**Usage:** "Velocity is the vector, speed is just the scalar you get from its length."
**Related:** vector (Vector2, Vector3), vector length (magnitude, squared distance), SIMD (vector instructions, SSE, AVX, NEON)
**Plain:** An ordinary single number that says how much, but not which way.
**Simple:** A thermometer reading: it tells you how warm it is, with no direction involved.

### matrix (4x4 matrix)
**Meaning:** A grid of numbers, usually four by four in 3D engines, that stores a combination of translation, rotation and scale. Multiplying a point by it moves the point into another space, and matrices can be chained, where the order of multiplication matters.
**Usage:** "Multiply the parent's world matrix with the child's local one to get where the child ends up."
**Related:** transform (position, rotation, scale), model view projection matrix (MVP), inverse matrix, row-major vs column-major
**Plain:** A table of numbers that works as a recipe for moving, turning and resizing things in the game.
**Simple:** Dance instructions written as one card: turn, grow, step aside. Apply the card to every point and the whole shape follows.

### transform (position, rotation, scale)
**Meaning:** The data saying where an object is, how it is turned and how large it is, usually relative to its parent. The engine combines the transforms down the hierarchy into a world matrix used for rendering and collision.
**Usage:** "The sword is sideways because the imported mesh has a rotation baked into its transform."
**Related:** matrix (4x4 matrix), local space and world space, transform hierarchy (hierarchy), quaternion
**Plain:** The three facts that place an object in the game world: where, which way it faces and how big.
**Simple:** Placing a chair in a room: you choose the spot, which way it faces and whether it's a child's or an adult's size.

### quaternion
**Meaning:** A set of four numbers that engines use to store and combine 3D rotations. It avoids gimbal lock and blends smoothly between orientations, but its components are not angles, so you build it from an axis or Euler angles instead of editing it by hand.
**Usage:** "Don't set the quaternion's x value directly, build the rotation from an axis and an angle."
**Related:** Euler angles (pitch, yaw, roll), spherical interpolation (slerp), gimbal lock, transform (position, rotation, scale)
**Plain:** A compact way for a game to remember how something is turned. The four numbers mean little to people but behave well in calculations.
**Simple:** Instead of three separate twists, it says "turn this much around that one line", like spinning a globe on a tilted stick.

### Euler angles (pitch, yaw, roll)
**Meaning:** A rotation written as three angles applied one after another, typically pitch for up and down, yaw for left and right and roll for tilting sideways. They are easy to read in an inspector, but the result depends on the order used.
**Usage:** "Store yaw and pitch separately for the camera and clamp pitch so it can't flip over."
**Related:** quaternion, gimbal lock, transform (position, rotation, scale)
**Plain:** Three numbers describing how something is turned: nodding, shaking side to side and tilting.
**Simple:** Your head: nod yes, shake no, tilt toward a shoulder. Those three movements are pitch, yaw and roll.

### gimbal lock
**Meaning:** A problem with three-angle rotations where a middle rotation of 90 degrees lines up the other two axes, so one direction of turning is lost. In engines it shows as cameras or objects that snap or spin oddly when looking straight up or down.
**Usage:** "The turret goes wild at straight up, that's gimbal lock from editing Euler angles directly."
**Related:** Euler angles (pitch, yaw, roll), quaternion, spherical interpolation (slerp)
**Plain:** At certain angles, two of the three turning controls end up doing the same thing, so you can no longer turn one particular way.
**Simple:** A camera tripod tilted straight down: panning and rolling now spin the picture the same way.

### dot product
**Meaning:** An operation on two vectors that returns one number. For unit vectors it is the cosine of the angle between them: 1 when they point the same way, 0 at right angles and -1 when opposite.
**Usage:** "Take the dot of the guard's forward and the direction to the player to see if they're in the view cone."
**Related:** cross product, normalization (unit vector), vector (Vector2, Vector3)
**Plain:** A quick calculation that tells the game how much two directions agree, for example whether an enemy is in front of you or behind.
**Simple:** Asking how much the wind is behind a cyclist: fully helping, blowing sideways or straight against them.

### cross product
**Meaning:** An operation on two 3D vectors that returns a third vector at right angles to both, with a length that grows with the area between them. Engines use it for surface normals, building axis frames and telling whether a target is left or right.
**Usage:** "Cross the two triangle edges to get the normal, and swap them if it points inward."
**Related:** dot product, coordinate system handedness (left-handed, right-handed), vector (Vector2, Vector3)
**Plain:** From two directions, it works out a third one sticking straight out of the flat surface they form.
**Simple:** Lay two pencils flat on a table from the same point. The result points straight up from the table, or straight down.

### normalization (unit vector)
**Meaning:** Dividing a vector by its length so the result has length one and keeps only the direction. It is needed before using dot products as angle measures or scaling by speed, and a zero vector must be handled because it has no direction.
**Usage:** "Diagonal movement is faster because you never normalized the input vector."
**Related:** vector length (magnitude, squared distance), dot product, vector (Vector2, Vector3), NaN (not a number)
**Plain:** Shrinking or stretching an arrow to a standard length, so only the way it points matters.
**Simple:** A signpost: it shows which way to go, and the size of the arrow says nothing about the distance.

### vector length (magnitude, squared distance)
**Meaning:** The size of a vector, computed as the square root of the sum of its squared components, used for distances and speeds. For range checks engines often compare squared length with the squared radius, which gives the same answer without the square root.
**Usage:** "Compare squared distance against range times range, we do this for thousands of units."
**Related:** normalization (unit vector), spatial query (radius query, nearest neighbor), dot product
**Plain:** How long an arrow is, which in a game usually means how far apart two things are or how fast something moves.
**Simple:** A string pulled tight between two pins: its length tells you how far apart they are, whichever direction it runs.

### linear interpolation (lerp)
**Meaning:** Calculating a value between two others by a fraction: 0 gives the start, 1 the end and 0.5 the midpoint. Engines use it for positions, colors, volumes and animation blending.
**Usage:** "Lerp the health bar from the old value to the new one over half a second."
**Related:** easing function (ease in, ease out), spherical interpolation (slerp), frame-rate-independent smoothing (exponential damping)
**Plain:** Finding a point partway between two things, so a game can change gradually instead of jumping.
**Simple:** Mixing hot and cold water: none, half or all of the way toward hot gives every temperature in between.

### frame-rate-independent smoothing (exponential damping)
**Meaning:** Moving a value toward a target by a fraction computed as one minus an exponential of negative rate times delta time. Unlike calling lerp with a fixed fraction every frame, it produces the same motion over time at any frame rate.
**Usage:** "The camera follows much tighter at 240 fps, switch the fixed lerp to exponential damping."
**Related:** linear interpolation (lerp), delta time (deltaTime, dt), frame-rate independence
**Plain:** A way to make things glide toward a goal at the same speed on fast and slow computers alike.
**Simple:** Coffee cooling loses part of its remaining heat each minute. Checking it more often doesn't make it cool any faster.

### spherical interpolation (slerp)
**Meaning:** Blending between two rotations, usually quaternions, along the shortest arc at constant angular speed. It is used for turning characters, cameras and bone blending, where plain linear blending would change speed or shrink the value.
**Usage:** "Slerp the enemy toward the player's direction so it doesn't snap around."
**Related:** quaternion, linear interpolation (lerp), animation graph (anim graph evaluation)
**Plain:** Turning smoothly and evenly from facing one way to facing another, by the shortest route.
**Simple:** A clock hand sweeping steadily from twelve to three, instead of jumping or going the long way around.

### easing function (ease in, ease out)
**Meaning:** A curve that reshapes progress from 0 to 1 so motion starts gently, ends gently or overshoots instead of moving at constant speed. Games apply it to menus, cameras, doors and other tweened values.
**Usage:** "Put an ease out on the inventory panel, right now it stops like it hit a wall."
**Related:** linear interpolation (lerp), spline (Bezier curve, Catmull-Rom), curve editor (animation curve editor)
**Plain:** It makes movements speed up or slow down naturally, so they don't look mechanical.
**Simple:** An elevator starts softly and slows before your floor, instead of jerking into motion and stopping dead.

### spline (Bezier curve, Catmull-Rom)
**Meaning:** A smooth curve defined by a few control points. Catmull-Rom passes through its points, while a Bezier curve is pulled toward its inner handles, and games use them for camera tracks, roads, rails and patrol paths.
**Usage:** "The minecart follows a spline, drag the points if the turn is too sharp."
**Related:** easing function (ease in, ease out), linear interpolation (lerp), curve compression
**Plain:** A smooth line drawn by placing a few points, which things in the game can follow.
**Simple:** Bending a flexible strip around some pins on a board gives a smooth curve, and moving one pin reshapes it.

### floating-point precision (float error)
**Meaning:** Floats store only a limited number of significant digits, so results are rounded and the gap between representable values grows with magnitude. Engines see this as jitter far from the origin, drifting sums and failed equality checks.
**Usage:** "Animations shake twenty kilometers out, that's float precision, not the rig."
**Related:** floating origin (origin shifting, origin rebasing), epsilon comparison (nearly equal), large world coordinates (double precision world), fixed-point math
**Plain:** Computers keep decimal numbers only approximately. In games, the tiny errors can add up or become visible far away from the center of the map.
**Simple:** A ruler with marks that get further apart the farther you go: fine near zero, too coarse for small details at the far end.

### floating origin (origin shifting, origin rebasing)
**Meaning:** Periodically moving the whole world so the player or camera is close to zero again, which keeps float precision high where it matters. All positions, physics state, particles and networked coordinates must be shifted consistently.
**Usage:** "After the origin rebase the trail particles jumped, they stored positions in the old coordinates."
**Related:** floating-point precision (float error), large world coordinates (double precision world), world partitioning (subworlds)
**Plain:** Instead of the player wandering far from the center of the map, the game slides the map back under them, unnoticed.
**Simple:** A treadmill: you keep walking, but you stay in the middle of the room.

### large world coordinates (double precision world)
**Meaning:** Storing world positions as 64-bit floating point numbers so very large maps stay precise. Rendering on the GPU usually still works with 32-bit values relative to the camera, and the larger type costs memory and some processing time.
**Usage:** "With large world coordinates on, the space level no longer needs our origin shifting hack."
**Related:** floating-point precision (float error), floating origin (origin shifting, origin rebasing), world unit (unit scale)
**Plain:** The game uses more detailed numbers for locations, so huge worlds don't start shaking far from the center.
**Simple:** Writing measurements with more decimal places: you can describe a whole country and still point at one brick.

### fixed-point math
**Meaning:** Representing fractions as integers with an implied scale, for example storing thousandths of a unit. Integer arithmetic gives identical results across compilers and processors, which deterministic simulations need, at the cost of limited range and manual overflow care.
**Usage:** "The lockstep simulation runs in fixed-point so PC and console don't drift apart."
**Related:** deterministic lockstep, determinism, floating-point precision (float error)
**Plain:** Doing decimal math using only whole numbers, so every computer gets exactly the same answer.
**Simple:** Counting money in cents instead of euros with decimals: 250 cents is always exactly 250.

### NaN (not a number)
**Meaning:** A special floating point value produced by undefined operations such as zero divided by zero. It spreads through every calculation it touches and never equals itself, so a single NaN in a transform can make a character vanish or break physics.
**Usage:** "The ragdoll disappeared, something normalized a zero vector and now the bones are all NaN."
**Related:** floating-point precision (float error), normalization (unit vector), debug visualizers (debug draw)
**Plain:** A broken number that means "this calculation makes no sense". Anything computed from it is broken too.
**Simple:** One smudged, unreadable figure in a household budget: every total that includes it becomes unreadable as well.

### epsilon comparison (nearly equal)
**Meaning:** Treating two floating point numbers as equal when their difference is within a small tolerance, because rounding makes exact equality unreliable. The tolerance should fit the size of the values, since one fixed tiny number fails for large ones.
**Usage:** "Don't check if position equals target, check that the distance is below a small epsilon."
**Related:** floating-point precision (float error), fixed-point math, vector length (magnitude, squared distance)
**Plain:** The game accepts "close enough" when comparing decimal numbers, because tiny rounding differences are normal.
**Simple:** Two weighings of the same bag differ by a crumb. You still call it the same weight.

### coordinate system handedness (left-handed, right-handed)
**Meaning:** The convention that fixes which way the third axis points relative to the other two. Engines, modeling tools and graphics APIs differ, and converting wrongly mirrors models, flips triangle winding or inverts rotations.
**Usage:** "The text on the imported sign is backwards, the exporter didn't convert from right-handed."
**Related:** up axis (Y-up, Z-up), cross product, Assimp (Open Asset Import Library)
**Plain:** Programs disagree about which direction counts as forward or backward. Mix them up and models come in as mirror images.
**Simple:** Left and right gloves have the same fingers arranged as mirror images, and one doesn't fit the other hand.

### up axis (Y-up, Z-up)
**Meaning:** The coordinate axis an engine or modeling tool treats as vertical. Unity and Godot use Y, while Unreal and Blender use Z, so importers must rotate assets or they arrive lying on their side.
**Usage:** "The tree imports lying flat, check the up axis in the export settings."
**Related:** coordinate system handedness (left-handed, right-handed), import settings (import presets, import rules), world unit (unit scale)
**Plain:** Which of the three directions means "up". Programs don't all agree, so objects sometimes show up tipped over.
**Simple:** A map printed with east at the top: nothing is wrong with it, but you have to turn it before using it.

### world unit (unit scale)
**Meaning:** The real-world size that one unit of engine coordinates stands for, such as a meter in Unity or a centimeter by default in Unreal. Physics, lighting, audio falloff and imported assets all assume it, so mismatches cause wrong sizes and floaty movement.
**Usage:** "The character is a hundred times too big, the file was in centimeters and we read it as meters."
**Related:** up axis (Y-up, Z-up), import settings (import presets, import rules), large world coordinates (double precision world)
**Plain:** What "one step" of the game's measuring system means in real sizes.
**Simple:** A recipe saying "add 5" is useless until you know whether it means grams, spoons or cups.

### local space and world space
**Meaning:** Local space measures position and rotation relative to an object's parent or to the object itself, while world space measures from the scene's fixed origin. The engine converts between them through the chain of parent transforms.
**Usage:** "You set the local position to the hit point, which is in world space, so the decal ends up far away."
**Related:** transform (position, rotation, scale), local-to-world transform, gizmo space (local space vs world space, coordinate space toggle)
**Plain:** "Two steps to my right" is local. An address on a map is world. The game constantly translates between the two.
**Simple:** A seat number inside a train stays the same while the train itself moves across the country.

### view space and clip space
**Meaning:** View space places everything relative to the camera. The projection step then turns it into clip space, a four-component form where the GPU cuts off what is outside the view before dividing by w to get screen-ready coordinates.
**Usage:** "The vertex shader has to output clip space, you're handing it view space positions."
**Related:** projection matrix (perspective, orthographic), model view projection matrix (MVP), local space and world space
**Plain:** Two intermediate steps on the way from the 3D world to the flat screen: first as seen from the camera, then trimmed to what fits in the picture.
**Simple:** A photographer first notes where things are relative to the lens, then crops whatever falls outside the frame.

### model view projection matrix (MVP)
**Meaning:** The product of the model, view and projection matrices, which takes a vertex from the object's own space to clip space in one multiplication. Engines often compute it per object or combine view and projection once per frame.
**Usage:** "Everything renders as a dot, check the multiplication order of your MVP."
**Related:** matrix (4x4 matrix), view space and clip space, projection matrix (perspective, orthographic), row-major vs column-major
**Plain:** One combined recipe that takes a point on a 3D model and works out where it lands on screen. MVP stands for model, view, projection.
**Simple:** Instead of giving three sets of directions one after another, you give one combined route straight to the destination.

### projection matrix (perspective, orthographic)
**Meaning:** The matrix that defines how the camera's view volume maps to the screen. Perspective makes distant objects smaller, while orthographic keeps their size regardless of distance, which suits 2D games, UI and shadow maps for sunlight.
**Usage:** "The minimap camera should use an orthographic projection, otherwise tall buildings lean."
**Related:** view space and clip space, model view projection matrix (MVP), plane equation
**Plain:** It decides how the 3D world is flattened into a picture: like a real camera, or like a technical drawing.
**Simple:** In a photo, railway tracks seem to meet far away. On an architect's floor plan, parallel lines stay parallel.

### inverse matrix
**Meaning:** The matrix that reverses another one's transformation. Engines use it to bring world positions into an object's local space or to turn a mouse position on screen into a ray in the world, and a zero scale makes a matrix impossible to invert.
**Usage:** "Multiply the hit point by the inverse of the object's world matrix to store it locally."
**Related:** matrix (4x4 matrix), local space and world space, ray (line segment test)
**Plain:** The undo button for a movement, turn or resize described by numbers.
**Simple:** If the directions say "three left, then turn", the inverse says "turn back, then three right" and returns you to the start.

### row-major vs column-major
**Meaning:** Two conventions for laying out a matrix's numbers in memory, row by row or column by column. If C++ code and shaders assume different ones, the matrix arrives transposed, and this is separate from whether vectors are multiplied from the left or right.
**Usage:** "The translation landed in the wrong slots, the shader reads the matrix column-major."
**Related:** matrix (4x4 matrix), model view projection matrix (MVP), GLM (OpenGL Mathematics)
**Plain:** Whether a table of numbers is stored line by line or column by column. Both work, as long as writer and reader agree.
**Simple:** Reading a timetable across when it was filled in downward gives every entry to the wrong slot.

### non-uniform scale
**Meaning:** Scaling an object by different amounts along different axes. It can shear rotated children, requires normals to be transformed with the inverse transpose matrix, and some physics shapes such as spheres can't follow it.
**Usage:** "Don't stretch the parent to three by one by one, the rotated wheels turn into ellipses."
**Related:** transform (position, rotation, scale), transform hierarchy (hierarchy), inverse matrix, bounding sphere
**Plain:** Stretching something more in one direction than another, which can distort whatever is attached to it.
**Simple:** Stretching a photo only sideways makes round faces oval and tilted things look skewed.

### axis-aligned bounding box (AABB)
**Meaning:** A box around an object whose sides stay parallel to the world axes, stored as minimum and maximum corners. Overlap tests take only a few comparisons, so engines use it for broad checks, though it grows loose when the object rotates.
**Usage:** "Test the AABBs first and only run the exact triangle check if they overlap."
**Related:** oriented bounding box (OBB), bounding sphere, dynamic AABB tree (dynamic bounding volume tree), spatial culling
**Plain:** An invisible box drawn around an object, never tilted, used to quickly check whether two things could be touching. AABB stands for axis-aligned bounding box.
**Simple:** Packing an umbrella held diagonally in an upright carton: easy to stack and compare, but with lots of empty space.

### oriented bounding box (OBB)
**Meaning:** A bounding box that rotates with its object, described by a center, half sizes and an orientation. It fits long or tilted shapes more tightly than an axis-aligned box, but overlap tests cost more.
**Usage:** "The rotated beam's AABB catches everything nearby, switch that check to an OBB."
**Related:** axis-aligned bounding box (AABB), bounding sphere, bounding volume (BV)
**Plain:** A snug invisible box that turns along with the object it surrounds.
**Simple:** A guitar case tilts when you tilt it and stays close to the guitar's shape, unlike a big upright crate.

### bounding sphere
**Meaning:** A sphere, given by center and radius, that encloses an object. Testing two for overlap only compares their center distance with the sum of radii and rotation doesn't matter, but long thin objects fit poorly.
**Usage:** "Cull with bounding spheres first, it's just one distance check per object."
**Related:** axis-aligned bounding box (AABB), oriented bounding box (OBB), spatial culling, vector length (magnitude, squared distance)
**Plain:** An invisible ball around an object that lets the game check very quickly whether something is near.
**Simple:** Two people with outstretched arms can only touch if they stand closer than their combined reach.

### ray (line segment test)
**Meaning:** A start point and a direction, optionally with a maximum length, that the engine tests against geometry to find what it hits first. It is used for mouse picking, hitscan weapons, ground checks and enemy line of sight.
**Usage:** "Cast a short ray downward to see if the character is standing on something."
**Related:** spatial query (radius query, nearest neighbor), bounding volume (BV), inverse matrix, plane equation
**Plain:** An invisible straight line shot through the game world to find out what is in the way.
**Simple:** Shining a laser pointer: the first thing the dot lands on is what you're aiming at.

### plane equation
**Meaning:** A way to describe an infinite flat surface with a normal vector and a distance from the origin. Putting a point into it gives a signed distance telling which side the point is on, which is the basis of frustum culling.
**Usage:** "If the sphere is farther than its radius behind any frustum plane, skip it."
**Related:** dot product, spatial culling, bounding sphere, projection matrix (perspective, orthographic)
**Plain:** A formula for an endless flat sheet that lets the game ask whether something is in front of it or behind it.
**Simple:** A long fence across a field: for any sheep you can say which side it's on and how far from the fence.

### barycentric coordinates
**Meaning:** Three weights adding up to one that describe a point inside a triangle as a mix of its corners. The GPU uses them to blend colors and texture coordinates across surfaces, and engines use them to read data at a ray hit.
**Usage:** "Use the barycentrics from the raycast to get the exact UV where the bullet hit."
**Related:** linear interpolation (lerp), ray (line segment test), mesh compression (quantization)
**Plain:** Numbers saying how close a spot in a triangle is to each of its three corners, used to mix what the corners carry.
**Simple:** A smoothie from three fruits: the share of each fruit says exactly which mix you have.

### Perlin and simplex noise (gradient noise)
**Meaning:** Functions that return smooth, repeatable pseudo-random values where nearby inputs give similar results. Games layer several frequencies of them for terrain heights, clouds, wind and camera shake.
**Usage:** "Add a second octave of noise with smaller scale, the hills look too smooth."
**Related:** gameplay RNG streams (seeded per-system random), terrain editor (landscape tools), chunk loading (voxel chunks)
**Plain:** A way to make randomness that changes gently, so generated hills and clouds look natural instead of jagged.
**Simple:** Static on a screen jumps wildly from dot to dot, while rolling hills change bit by bit. This noise makes the hills.

### hash function (fast non-cryptographic hash, xxHash, FNV)
**Meaning:** A function that turns a name or block of data into a fixed-size number, quickly and with few accidental collisions. Engines use it for asset and string IDs, hash maps and cache keys, not for security.
**Usage:** "Hash the tag names at build time so we compare integers instead of strings at runtime."
**Related:** string interning (name table, hashed string IDs), concurrent hash map (thread-safe map), desync checksum (state hash)
**Plain:** It boils any text or data down to a number that can be looked up and compared quickly.
**Simple:** A cloakroom ticket: a big bulky coat is represented by a short number that is easy to match.

### bitmask (flags, layer mask)
**Meaning:** An integer whose individual bits each stand for a yes or no option, combined and tested with bit operations. Engines use masks for collision layers, render layers and object state because they are compact and fast to compare.
**Usage:** "The bullet passes through walls because the wall layer isn't set in its collision mask."
**Related:** render layer (object layer), component mask (signature bitset), visibility flag (active state, enabled)
**Plain:** A single number that works as a row of on/off switches.
**Simple:** A row of light switches on one panel: one glance tells you which rooms are lit.

### lookup table (LUT)
**Meaning:** Precomputed results stored in an array or texture and read by index instead of being calculated each time. Engines use them for color grading, falloff curves and expensive shading terms, trading memory for speed, though a memory read can cost more than simple math.
**Usage:** "Bake the damage falloff into a LUT and designers can draw the curve themselves."
**Related:** cache (computed result cache), curve editor (animation curve editor), cache miss
**Plain:** A ready-made answer sheet: the game looks the result up instead of working it out again. LUT stands for lookup table.
**Simple:** A printed multiplication table on the wall saves you from calculating seven times eight every time.

### GLM (OpenGL Mathematics)
**Meaning:** A header-only C++ math library with vector, matrix and quaternion types that follow the naming and behavior of the GLSL shading language. Custom engines use it for transforms and cameras, and its defaults follow OpenGL conventions, which need configuring for other graphics APIs.
**Usage:** "With Vulkan, set GLM to a zero-to-one depth range or your near geometry gets clipped."
**Related:** engine math library (vectors, matrices, quaternions), row-major vs column-major, view space and clip space
**Plain:** A free toolbox of ready-made 3D math for C++ programmers who build their own graphics or engines.
**Simple:** Buying a good set of measuring tools instead of carving your own ruler before every project.
