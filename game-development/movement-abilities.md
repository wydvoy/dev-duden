# Movement abilities

Names for the moves and movement systems players use, from wall jumps to drifting.

### wall jump and wall slide
**Meaning:** Moves that let a character cling to or slide down a wall and push off to the opposite side. A short grace period after leaving the wall and a brief loss of steering control make it feel reliable.
**Usage:** "Add 0.1 seconds of wall coyote time, the wall jump eats every second press."
**Related:** coyote time, double jump and dash, traversal mechanics, air control
**Plain:** Sliding slowly down a wall and jumping off it.
**Simple:** Kicking off the side of a swimming pool.

### ground pound (dive slam)
**Meaning:** A fast downward attack started in the air, often with a short hang before the drop, used to hit enemies, press switches or break floors.
**Usage:** "Hold the ground pound for four frames at the top, it reads so much heavier."
**Related:** fast fall, telegraphing, area of effect, shockwave effect
**Plain:** Jumping up and smashing straight down on something.
**Simple:** A cannonball jump into the pool.

### grappling hook (swing and pull)
**Meaning:** A tool that attaches a line to a point and then swings the player like a pendulum or pulls them towards it. Good versions are generous when picking the target and keep momentum on release.
**Usage:** "Let the grappling hook snap to anchors near the crosshair, nobody can hit them at speed."
**Related:** rope physics, momentum preservation, aim assist, traversal mechanics
**Plain:** A line that you shoot at something to swing on or be pulled along.
**Simple:** A child on a rope swing who lets go at the best moment.

### glide (paraglider, wing glide)
**Meaning:** Slowed falling with forward movement, turning height into distance. It makes tall places worth climbing and often costs stamina or needs updrafts to climb.
**Usage:** "The glide is too flat, players cross the whole map from one tower."
**Related:** terminal velocity, stamina system, verticality, movement mode
**Plain:** Falling slowly and floating forward at the same time.
**Simple:** A paper plane thrown from a balcony.

### crouch and slide
**Meaning:** Lowering the character to pass under things or be quieter, and turning a sprint into a short low slide. Standing up again must first check that there is room above.
**Usage:** "Check the ceiling before leaving crouch or the player's head ends up in the vent."
**Related:** sprint, overlap query, stealth system, primitive colliders
**Plain:** Making yourself small, or sliding along the floor after a run.
**Simple:** Sliding under a closing garage door.

### sprint (run toggle)
**Meaning:** A faster movement state, usually limited by stamina or by not being able to shoot. If running is always the better choice, players hold the button all the time and the choice is meaningless.
**Usage:** "There's no reason to walk, so either sprint costs something or make it the default speed."
**Related:** stamina system, field of view kick, character metrics, movement mode
**Plain:** Running faster for a while, usually at a price.
**Simple:** Racing for the bus: quick, but you can't do it all day.

### ledge grab and mantle
**Meaning:** Detecting the edge of a platform and letting the character hang from it or pull up onto it. It needs checks for a free edge, a fitting height and space on top.
**Usage:** "The mantle triggers on the lamp post, filter the ledge check by surface normal."
**Related:** traversal mechanics, motion warping, raycasting, ledge forgiveness
**Plain:** Catching an edge with your hands and climbing up.
**Simple:** Pulling yourself out of a swimming pool.

### swimming and diving movement
**Meaning:** A movement state for water with buoyancy, drag, up and down control, a breath meter and its own camera and sound. The change at the water surface is the hardest part to make smooth.
**Usage:** "The player bobs between walking and swimming at the shore, add a depth buffer zone."
**Related:** buoyancy, underwater absorption, movement mode, hysteresis
**Plain:** Rules for moving in water, including holding your breath.
**Simple:** Everything you do in a pool feels slower and softer than on land.

### ladder and rope climbing
**Meaning:** Restricting movement to a line with clear entry and exit points at both ends. Most ladder bugs come from getting on at the top and from being pushed off by collision.
**Usage:** "Snap to the ladder's centre and disable the capsule collision while climbing."
**Related:** traversal mechanics, movement mode, AI navigation link, state machine
**Plain:** Moving only up or down along a ladder or rope.
**Simple:** A lift that goes up and down but never sideways.

### moving platform attachment
**Meaning:** Carrying a character along with a platform by adding the platform's motion, so they don't slide off or jitter. On jumping, games decide whether that speed is kept.
**Usage:** "The player jitters on the lift because it moves in Update and the character in FixedUpdate."
**Related:** kinematic body, update order, momentum preservation, one-way platform
**Plain:** Making sure that a character standing on a moving thing moves with it.
**Simple:** Standing still on an escalator and still getting upstairs.

### one-way platform (jump-through platform)
**Meaning:** A platform that can be jumped through from below and stood on from above, usually with down plus jump to drop through. The check compares the character's previous position or direction of movement.
**Usage:** "You get pushed out sideways because the one-way platform turns solid while you're halfway through."
**Related:** collision filter data, tilemap, platformer, moving platform attachment
**Plain:** A floor you can jump up through, but don't fall through.
**Simple:** A cat flap that opens only one way.

### camera-relative movement
**Meaning:** Turning stick or key input into a world direction based on where the camera looks, so "up" always moves away from the viewer. The camera's tilt must be removed first, or the character slows when looking down.
**Usage:** "Forward gets slower when I look at the floor, flatten the camera vector before normalising."
**Related:** basis vectors, third-person camera, WASD, tank controls
**Plain:** Pressing up always moves you away from the camera.
**Simple:** Telling a friend on video "go left" as you see it, not as they stand.

### tank controls
**Meaning:** A scheme in which up and down move the character forward and back, and left and right rotate it, regardless of the camera. It stays consistent when fixed cameras cut, but feels stiff to many players.
**Usage:** "Keep tank controls as an option, the fixed cameras make them useful."
**Related:** camera-relative movement, fixed camera angles, survival horror, character controller
**Plain:** Steering a person like a vehicle: turn first, then drive.
**Simple:** Pushing a wheelbarrow: turn it, then walk.

### diagonal movement normalisation
**Meaning:** Limiting the length of the input direction so that two keys pressed together don't move the character about 41 percent faster. Clamping the length, instead of always normalising, keeps small stick movements slow.
**Usage:** "Speedrunners hold W and D because we forgot diagonal movement normalisation."
**Related:** unit vector, WASD, stick response curve, normalized vector
**Plain:** Making sure that walking diagonally isn't faster than walking straight.
**Simple:** A chess king: one step diagonally still counts as one step.

### turn smoothing (character facing rotation)
**Meaning:** Rotating a character towards its movement direction at a limited rate instead of snapping, with shorter times for small or slow characters. Movement itself should react at once, even if the body turns later.
**Usage:** "Turn the mesh over 0.1 seconds but let the capsule go the new way immediately."
**Related:** turn rate, responsiveness, turn-in-place animation, move towards
**Plain:** Letting a character turn round quickly but not in one jerk.
**Simple:** A dancer who swings round instead of flipping like a coin.

### drifting (drift boost)
**Meaning:** Sliding a vehicle sideways through a bend on purpose. Arcade games often treat it as a state with its own steering and reward a long drift with a burst of speed.
**Usage:** "Fake it: when drift is held, cut the side grip and rotate the kart model extra."
**Related:** raycast vehicle, friction model, racing game, slipstream
**Plain:** Letting a car slide around a corner and still controlling it.
**Simple:** Sliding round the kitchen corner in socks.

### slipstream (drafting in racing)
**Meaning:** A speed gain for driving close behind another vehicle, modelled on lower air resistance. It keeps races close and gives the car behind a chance to overtake.
**Usage:** "Widen the slipstream cone, players don't notice they're in it."
**Related:** racing game, rubber-banding AI, comeback mechanic, drifting
**Plain:** Going faster because someone in front breaks the wind for you.
**Simple:** Cycling close behind a lorry.

### ghost replay (time trial ghost)
**Meaning:** A recorded run shown as a transparent racer that can't be touched, so players race against themselves, friends or the best time.
**Usage:** "Store inputs plus a position every second so the ghost can't drift off the track."
**Related:** time trial, replay system, leaderboard, deterministic step
**Plain:** A see-through copy of an earlier run that you race against.
**Simple:** Racing your own shadow from yesterday.

### time trial
**Meaning:** A mode in which the player tries to finish a course as fast as possible, alone and usually without random events, compared by leaderboards or medals.
**Usage:** "Remove the random traffic from the time trial, the times aren't comparable."
**Related:** ghost replay, speedrunning, leaderboard, determinism
**Plain:** Playing against the clock instead of against other people.
**Simple:** Timing how fast you can run round the block.

### flight controls (arcade and simulation flight)
**Meaning:** Schemes for steering aircraft. Arcade ones point the nose where the stick aims and level off by themselves, while simulation ones control pitch, roll and yaw separately with lift and stall.
**Usage:** "Auto-level the ship in arcade flight, testers lose the horizon after two loops."
**Related:** flight simulator, invert Y, turn rate, 3D navigation for flying AI
**Plain:** The way a player steers something in the air, either simple or realistic.
**Simple:** A kite that steadies itself, compared with a real plane.
