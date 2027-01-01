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

### blink and teleport dash (short-range teleport)
**Meaning:** An instant move to a nearby point, skipping the space between. The code must test the destination for walls, floors and other characters, and design has to decide whether it passes through obstacles and projectiles.
**Usage:** "Blink put me inside the wall; sweep a capsule to the target before you move the player."
**Related:** double jump and dash, sweeps / raycasts, depenetration, invincibility frames
**Plain:** A move that makes a character vanish and appear a short distance away.
**Simple:** Like cutting a few frames out of a film, so the actor is suddenly on the other side of the room.

### rocket jump (explosive jump)
**Meaning:** Using the knockback of one's own explosion to jump far higher or farther than normal, paying with health. It began as an exploit of shooter physics and became a celebrated skill that some games support on purpose.
**Usage:** "Reduce self-damage on the launcher so rocket jumping stays worth the risk."
**Related:** knockback, bunny hopping and strafe jumping, splash damage, emergence
**Plain:** Shooting an explosive at your own feet to be thrown up to a high place.
**Simple:** Like jumping off a seesaw at the moment someone heavy lands on the other end.

### wavedash (wavedashing)
**Meaning:** A movement technique, best known from platform fighters, in which a diagonal air dodge into the ground turns into a slide while the character stays free to act. It shows how a physics side effect can deepen a game.
**Usage:** "Wavedashing wasn't planned, but it's why people still play the old version."
**Related:** frame data, cancel window, momentum preservation, fighting game
**Plain:** A trick of dodging into the ground so the character slides and can attack straight away.
**Simple:** Like a sock slide across a polished floor that ends with you already swinging the pillow.

### slide cancel (movement cancel)
**Meaning:** Cutting a slide short with another action to keep its speed boost while skipping the slow recovery. Players chain it to move faster than sprinting, so designers often add a cooldown or stamina cost.
**Usage:** "Slide cancelling is faster than sprinting now, so give the slide a short cooldown."
**Related:** crouch and slide, animation cancelling, sprint
**Plain:** A trick that stops a slide early, so you keep the speed without the slow stand-up.
**Simple:** Like hopping off a moving escalator one step before the end to save a second.

### zipline
**Meaning:** A cable that carries a character quickly between two points, used as a shortcut, a combat route or a one-way descent. Design decisions include whether players can shoot, jump off or be hit while riding.
**Usage:** "Let people drop off the zipline early, otherwise snipers just wait at the end."
**Related:** traversal mechanics, spline tools, shortcuts, flanking routes
**Plain:** A rope that players can slide along to cross a gap quickly.
**Simple:** Like the cable ride at the adventure playground: quick and fun, but everyone sees you coming.

### gravity flip (gravity switching)
**Meaning:** A mechanic that turns the direction of gravity, for example so that the ceiling becomes the floor. Controls, camera and level geometry must work in every orientation, which roughly doubles the surfaces to test.
**Usage:** "With gravity flip the ceiling is a floor, so it needs collision and art too."
**Related:** gravity, camera-relative movement, environmental puzzle, precision platformer
**Plain:** A game trick in which down suddenly becomes up and you walk on the ceiling.
**Simple:** Like turning a snow globe over and seeing the little houses' roofs become the ground.

### rewind mechanic (time rewind)
**Meaning:** Letting players reverse recent time to undo a mistake or solve puzzles, usually by recording positions and states in a ring buffer and playing them backwards. Memory use grows with the number of objects and seconds stored.
**Usage:** "Store ten seconds of transforms per object for rewind, and interpolate between the samples."
**Related:** ring buffer, ghost replay, time scale, game state
**Plain:** A power that runs the last few seconds backwards, so you can try again.
**Simple:** Like pulling a pencil line back into the pencil and drawing it again, better this time.

### prone and lean (stances)
**Meaning:** Lying flat and leaning around corners, two stances of tactical shooters beyond standing and crouching. Both change the hitbox, camera height and accuracy, and prone in particular needs body alignment on slopes.
**Usage:** "Prone on stairs looks broken; block it there or align the body to the slope."
**Related:** crouch and slide, peek behavior, tactical shooter, hitbox and hurtbox
**Plain:** Lying down or leaning around a corner to be harder to see and hit.
**Simple:** Like peeking round the kitchen door in hide and seek: one eye out, the rest of you safe.

### tech and wake-up roll (ukemi, quick recovery)
**Meaning:** A timed input on hitting the ground that lets a character recover quickly or roll away instead of lying helpless. It gives the knocked-down player a choice and the attacker a guess.
**Usage:** "Add a tech roll so getting knocked down isn't four seconds of watching."
**Related:** mixups and okizeme, knockback, invincibility frames, input buffering
**Plain:** A well-timed button press that gets you back on your feet right after falling.
**Simple:** Like a judo student who slaps the mat, rolls and is standing again before the thud is over.

### locomotion
**Meaning:** All the ways a character or player moves through the world: walking, running, jumping, climbing, swimming and vehicles, plus the animation that matches them. In VR it also means the chosen movement method, which affects comfort.
**Usage:** "Lock down locomotion first, every level size depends on it."
**Related:** character controller, locomotion animation, jump (jumping), motion sickness
**Plain:** How you get around in a game.
**Simple:** On foot, by ladder, swimming or on horseback: each is a different way of moving, and each needs its own rules.

### jump (jumping)
**Meaning:** The basic leap, defined by its height, distance, time to the top, gravity on the way down and how much you can steer in the air. Designers tune these numbers together, because levels are built around them.
**Usage:** "Give the jump a faster fall, it feels like we're on the moon."
**Related:** coyote time, jump buffering, variable jump height, air control
**Plain:** Making your character leap. How high and how quickly it happens changes how the whole game feels.
**Simple:** A ball tossed gently hangs in the air, a heavy one drops fast. Game makers pick which feeling they want.

### wall run
**Meaning:** A move where the character runs along a vertical surface for a short time or distance before falling or jumping off. The game detects a suitable wall, aligns the character to it and reduces gravity meanwhile.
**Usage:** "Wall run cancels too early on curved walls, check the surface normal every frame."
**Related:** wall jump and wall slide, parkour system (freerunning), raycast, traversal flow (parkour line)
**Plain:** Running sideways along a wall for a moment.
**Simple:** Like a skateboarder carried along a curved wall by speed: slow down and you drop.

### vault (vaulting)
**Meaning:** A quick move over a low obstacle such as a fence or table without a full jump. The game checks obstacle height and depth and that there is room beyond, then plays a matched animation.
**Usage:** "The vault triggers on crates with a wall behind them, check the landing space first."
**Related:** parkour system (freerunning), motion warping, ledge grab, raycast
**Plain:** Hopping over something low without stopping.
**Simple:** Putting one hand on a fence and swinging your legs over it.

### parkour system (freerunning)
**Meaning:** Movement code that reads the surroundings and picks a fitting climb, vault, slide or jump, often from a single held button, then blends animations to match the exact geometry.
**Usage:** "The parkour system needs clearly tagged ledges, or it grabs random pipes."
**Related:** vault (vaulting), wall run, motion warping, traversal flow (parkour line)
**Plain:** A system that lets your character flow over walls, roofs and obstacles without you controlling every hand and foot.
**Simple:** You say "go forward", and the character works out whether to hop, climb or slide, like someone who knows the route.

### strafing (sidestep)
**Meaning:** Moving sideways or diagonally while continuing to face forward, so the player can dodge and keep aiming. Characters need matching side-step animations, and diagonal input must be normalized to avoid extra speed.
**Usage:** "Diagonal strafing is faster than running, normalize the movement vector."
**Related:** counter-strafing, strafe acceleration (air strafing), animation blend space, vector normalization
**Plain:** Stepping left or right while still looking ahead.
**Simple:** A goalkeeper shuffling along the goal line without ever turning away from the ball.

### walk speed and run speed
**Meaning:** The base movement values of a character. Together with acceleration they set how the game feels, and they fix travel times, jump distances and therefore how big levels need to be.
**Usage:** "If we raise run speed now, every gap in the game changes."
**Related:** level metrics testing (walk time), locomotion, movement speed stat (move speed bonus), acceleration
**Plain:** How fast your character moves when walking and when running.
**Simple:** A town that takes ten minutes to stroll across takes far less at a sprint, so speed decides how big it feels.

### backpedal speed (slower backwards movement)
**Meaning:** A reduced speed when moving away from the facing direction. It stops players from retreating while attacking as fast as pursuers, and matches how backward movement looks and feels.
**Usage:** "Lower backpedal speed so melee enemies can actually catch a shooter."
**Related:** kiting, strafing (sidestep), walk speed and run speed, game balance
**Plain:** Your character walks backwards more slowly than forwards.
**Simple:** You can jog forward easily, but walking backwards you go carefully, so someone can catch up.

### movement speed stat (move speed bonus)
**Meaning:** A character value that items and effects raise or lower. Because speed helps with dodging, chasing and escaping at once, games often cap it or reduce the value of stacked bonuses.
**Usage:** "Everyone builds move speed first, add diminishing returns."
**Related:** diminishing returns, buff and debuff, soft cap, walk speed and run speed
**Plain:** A number that says how fast your character is, which gear and effects can change.
**Simple:** Light running shoes help in tag both to catch others and to get away, which is why everyone wants them.

### jetpack
**Meaning:** A movement ability giving upward thrust while a button is held, usually limited by fuel or heat that recharges on the ground. It opens vertical routes, which level and combat design must account for.
**Usage:** "With the jetpack, half our walls aren't walls anymore."
**Related:** hover, air control, resource meter, out of bounds
**Plain:** A device that lets your character fly upward for a short while until it runs out.
**Simple:** Like holding your breath underwater: it works for a short while, then you need a break before doing it again.

### hover
**Meaning:** An ability that holds a character or vehicle in the air for a short time or slows its fall to almost nothing. It gives time to aim a landing or cross a gap.
**Usage:** "Let the hover end with a little warning flicker so players aren't dropped by surprise."
**Related:** jetpack, glide, air control, cooldown
**Plain:** Floating in the air for a moment instead of falling.
**Simple:** Like a hummingbird pausing beside a flower before moving on.

### bounce pad (jump pad, launch pad)
**Meaning:** A surface that throws the player up or across on contact, with a set velocity or an arc to a target point. Designers often limit air control during flight so the landing is reliable.
**Usage:** "Set the jump pad to a target position instead of a raw force, so landings don't drift."
**Related:** trigger volume, projectile motion, air control, traversal flow (parkour line)
**Plain:** A spot that flings you into the air when you step on it.
**Simple:** A trampoline aimed at a balcony: step on it and you land up there every time.

### conveyor belt
**Meaning:** A floor or surface that adds its own velocity to anything standing on it. The character controller has to combine that with player movement and decide whether the speed carries over when jumping off.
**Usage:** "You lose the conveyor momentum when you jump, that feels wrong."
**Related:** moving platform, character controller, momentum-based movement, moving hazard timing
**Plain:** A moving floor that carries you along.
**Simple:** The moving walkway at an airport: walk with it and you're fast, walk against it and you barely advance.

### ice physics (slippery floor)
**Meaning:** Movement with very low friction or deceleration, so the character starts, turns and stops slowly and keeps sliding. It is usually a surface property that changes the movement values.
**Usage:** "Ice should slide, but still give a bit of steering or it feels broken."
**Related:** physics material, friction, momentum-based movement, surface type
**Plain:** A slippery floor where your character keeps gliding after you let go.
**Simple:** Walking in socks on a polished floor: you can't stop exactly where you want.

### quicksand and mud (movement slowing terrain)
**Meaning:** Ground that lowers speed or jump height, or slowly pulls the character under. Clear visuals and an escape method keep it a fair obstacle, and it can force route choices in fights.
**Usage:** "Halve the speed in mud and disable the dash there."
**Related:** surface type, trigger volume, buff and debuff, hazard
**Plain:** Sticky or sinking ground that makes you slow.
**Simple:** Wading through deep snow: every step takes longer, so you think about walking around it.

### ladder dismount (climb exit)
**Meaning:** The transition off a ladder at the top or bottom: detecting the end, playing the right animation and placing the character safely on the floor without snapping, falling or getting stuck.
**Usage:** "The top dismount drops you back down the shaft, move the exit point forward."
**Related:** climbing system, character controller, root motion, snagging (geometry snag)
**Plain:** Getting off a ladder cleanly at either end.
**Simple:** The last step of a ladder onto a roof is the awkward one, and games have to handle it on purpose.

### rope swing
**Meaning:** Hanging from a rope and swinging like a pendulum, where input adds momentum and the release moment decides the direction and distance of the jump. It is often simulated simply rather than with a full physics rope.
**Usage:** "Give a little release boost, players miss the ledge by a hair."
**Related:** grappling hook, momentum-based movement, pendulum motion, coyote time
**Plain:** Swinging on a rope and letting go at the right moment to fly across.
**Simple:** On a playground swing, jumping off at the front of the swing carries you farthest.

### ledge drop (drop down, hang)
**Meaning:** A deliberate way to leave an edge, such as turning to hang from it before letting go. It shortens the fall, prevents accidental drops and lets players peek at what is below.
**Usage:** "Crouching at an edge should hang, not just walk off."
**Related:** ledge grab, fall damage, leap of faith, camera framing
**Plain:** Lowering yourself carefully over an edge instead of jumping off.
**Simple:** Sitting on a wall and hanging by your hands first makes the drop to the ground much shorter.

### fall damage
**Meaning:** Health lost when landing after falling too far or too fast, often scaled between a safe height and a lethal one. It adds risk to height, and games with much vertical movement sometimes remove it.
**Usage:** "Base fall damage on landing speed, so the glide cancels it properly."
**Related:** ledge drop (drop down, hang), jump (jumping), health system, level metrics testing (walk time)
**Plain:** Your character gets hurt by falling from high up.
**Simple:** Hopping off a chair is fine, jumping off a garage roof is not.

### triple jump (combo jump)
**Meaning:** A chain where jumps timed right after each landing grow stronger, with the third reaching much higher. It rewards rhythm and momentum and is a known move in 3D platformers.
**Usage:** "The window for the triple jump is too strict, widen it a few frames."
**Related:** double jump, momentum-based movement, jump buffering, movement tech (advanced movement)
**Plain:** Three jumps in a row, each timed right, with the last one the biggest.
**Simple:** Bouncing on a trampoline: each well-timed bounce takes you higher than the one before.

### charged jump (hold to jump higher)
**Meaning:** A jump whose strength builds while the button is held and launches on release, often with a meter or crouching pose. It adds planning and vulnerability, unlike a jump that starts instantly.
**Usage:** "Show the charge with a squash animation so players know when it's full."
**Related:** variable jump height, button hold (long press), jump (jumping), squash and stretch
**Plain:** Hold the button to gather power, then let go to leap higher.
**Simple:** Pulling back a spring: the longer you pull, the farther it shoots.

### air dodge
**Meaning:** A quick evasive move performed in mid-air, often with brief invulnerability and a limit of one per jump. Fighting and action games balance it so airborne players aren't helpless or untouchable.
**Usage:** "Reset the air dodge on landing only, not when you get hit."
**Related:** dodge roll, invincibility frames, double jump and dash (air dash), recovery
**Plain:** Darting out of the way while you're still in the air.
**Simple:** A basketball player twisting mid-jump to avoid a blocker.

### b-hop cap (bunny hop limiter)
**Meaning:** A rule that limits the speed gained by jumping again the instant you land, for example by clamping velocity or adding a landing penalty. It keeps chained jumps from outrunning the intended maximum.
**Usage:** "Without a b-hop cap, players cross the map in seconds."
**Related:** bunny hopping, strafe acceleration (air strafing), movement tech (advanced movement), friction
**Plain:** A limit that stops players from getting faster and faster by hopping constantly.
**Simple:** A speed governor on a scooter: you can keep pushing, but it won't go past the limit.

### strafe acceleration (air strafing)
**Meaning:** Gaining speed or curving sharply in mid-air by holding a strafe key while turning the view the same way. It grew from how some shooter engines add air velocity and is now often kept on purpose.
**Usage:** "Air strafing works because the speed check only looks along the input direction."
**Related:** bunny hopping, b-hop cap (bunny hop limiter), surfing (ramp surfing), air control
**Plain:** A trick where steering and looking sideways in the air makes you go faster.
**Simple:** A sailboat can pick up speed by angling across the wind rather than running straight with it.

### counter-strafing
**Meaning:** Briefly pressing the opposite direction key to cancel momentum and stop faster than by releasing. In tactical shooters where moving spoils accuracy, it lets a player shoot accurately sooner.
**Usage:** "He counter-strafes before every shot, that's why his first bullet lands."
**Related:** strafing (sidestep), movement accuracy penalty, deceleration, tactical shooter
**Plain:** Tapping the other way to stop at once, so your aim is steady.
**Simple:** Sliding left on a slippery floor, a quick push to the right stops you sooner than just waiting.

### noclip movement (ghost movement)
**Meaning:** A mode where the character or camera ignores collision and gravity and flies anywhere. Developers use it for debugging and inspecting levels, and spectator cameras work similarly.
**Usage:** "Fly over with noclip and check what's under the floor."
**Related:** debug console, free camera, spectator mode, collision detection
**Plain:** Flying freely through walls and floors, mainly used by developers to look around.
**Simple:** Like drifting through a house as a ghost to check the wiring behind the walls.

### click to move
**Meaning:** A control scheme where clicking a spot sends the character there using pathfinding. It is common in strategy games and top-down role-playing games and needs clear feedback for unreachable places.
**Usage:** "Show a marker where they clicked, and snap it to the nearest walkable point."
**Related:** pathfinding, navigation mesh, tap to move (touch movement), point-and-click adventure
**Plain:** You click on a place and your character walks there by itself.
**Simple:** Telling a taxi driver the address and letting them choose the streets.

### tap to move (touch movement)
**Meaning:** Touch control where tapping a destination makes the character path there. The game has to tell movement taps apart from taps on objects and buttons and forgive imprecise fingers.
**Usage:** "Give enemies a bigger tap area, or tap to move walks you into them."
**Related:** click to move, virtual joystick, pathfinding, touch input (touchscreen gestures)
**Plain:** Touch a spot on the screen and your character goes there.
**Simple:** Pointing at a chair and asking a friend to sit there, instead of guiding each step.

### grid-based movement (tile movement)
**Meaning:** Movement where characters occupy cells and travel from one cell to a neighboring one, often with a short animation between. It makes collision, range and turn rules simple and exact.
**Usage:** "Check the target tile before starting the step, not halfway through."
**Related:** tile map, turn-based combat, A* pathfinding, hex grid
**Plain:** The world is divided into squares, and you move square by square.
**Simple:** Like pieces on a chessboard: always on one square, never halfway between two.

### eight-direction movement
**Meaning:** 2D movement restricted to up, down, left, right and the four diagonals, matching a D-pad and letting sprites use a limited set of facing animations. Diagonal speed should be normalized.
**Usage:** "With eight directions we only draw five facings and mirror the rest."
**Related:** D-pad (directional pad), sprite sheet, vector normalization, grid-based movement (tile movement)
**Plain:** Your character can go in eight set directions, like the points of a simple compass.
**Simple:** A compass showing only north, northeast, east and so on, with nothing in between.

### twin-stick movement
**Meaning:** A scheme where one stick moves the character and the other independently aims or fires, allowing movement one way while shooting another. It is typical of top-down shooters.
**Usage:** "Keep the twin-stick aim when the move stick is idle, don't snap back to forward."
**Related:** analog stick, dead zone, top-down shooter, aim assist
**Plain:** One thumb moves you and the other chooses where you point.
**Simple:** Walking past a friend while waving at someone behind you: feet go one way, arm points another.

### momentum-based movement
**Meaning:** Movement where velocity builds and fades through acceleration, friction and slopes instead of jumping to full speed. Skill lies in keeping and redirecting speed, which makes levels play differently at different paces.
**Usage:** "Don't zero the velocity on landing, this is momentum-based."
**Related:** acceleration, friction, traversal flow (parkour line), movement tech (advanced movement)
**Plain:** Speed builds up gradually and carries on, so you have to plan your stops and turns.
**Simple:** Pushing a full shopping cart: slow to start, and it wants to keep rolling at the corner.

### skating and grinding (rail grinding)
**Meaning:** Sliding along rails, cables or edges, where the character snaps to a path and gains or keeps speed. The game follows a spline and handles balance, tricks and jumping off.
**Usage:** "Widen the snap range on rails, players keep landing just beside them."
**Related:** spline, momentum-based movement, snap to target, traversal flow (parkour line)
**Plain:** Riding along a rail or edge, often quickly and with tricks.
**Simple:** A skateboard locked onto a handrail, following it down the stairs.

### surfing (ramp surfing)
**Meaning:** Sliding along steep ramps that are too slanted to stand on, steering in the air controls to keep and gain speed. It emerged from certain shooter physics and became its own map type.
**Usage:** "Make the surf ramps smooth, any seam stops you dead."
**Related:** strafe acceleration (air strafing), bunny hopping, movement tech (advanced movement), snagging (geometry snag)
**Plain:** A trick of gliding along the side of a steep slope to go very fast.
**Simple:** Like a surfer riding the face of a wave: you can't stand still there, but you can steer and speed up.

### vehicle camera and steering assist
**Meaning:** Helpers that make game driving manageable: a chase camera that smoothly follows and looks into corners, and steering that limits angle at high speed or gently corrects slides. Real cars give cues that a screen can't.
**Usage:** "Reduce the steering angle at speed, the car spins out on a tap."
**Related:** camera smoothing, vehicle physics, racing assists (traction control, braking line), dead zone
**Plain:** The game helps you steer and moves the view so driving isn't too hard.
**Simple:** Training wheels you barely notice: they stop a small twitch from tipping you over.

### handbrake turn
**Meaning:** Locking the rear wheels so the back of the car loses grip and swings around a tight corner. Games often tune tire grip specially during the handbrake to make the slide easy to start and recover.
**Usage:** "Drop rear grip harder while the handbrake is held, it barely slides."
**Related:** drifting, vehicle physics, tire friction, racing assists (traction control, braking line)
**Plain:** Pulling the handbrake so the car slides its rear around a sharp bend.
**Simple:** Running past a lamppost and grabbing it to whip yourself around the corner.

### racing assists (traction control, braking line)
**Meaning:** Optional aids such as traction control, anti-lock brakes, auto braking, steering help and a colored line showing where to slow down. They widen the audience, and players turn them off as they improve.
**Usage:** "Let each assist be toggled separately, not just easy or hard."
**Related:** racing line, vehicle physics, accessibility options, difficulty settings
**Plain:** Helpers you can switch on to make driving easier, like a painted line showing the best way.
**Simple:** Parking sensors in a real car: you still drive, but you get help at the tricky moment.

### nitro boost (turbo)
**Meaning:** A temporary burst of extra acceleration in racing games, limited by a gauge or pickups and often refilled by drifting or risky driving. Timing its use is the main decision.
**Usage:** "Fill the nitro meter from drifts so there's a reason to take corners sideways."
**Related:** drifting, resource meter, pickup, rubber banding
**Plain:** A short rush of extra speed that you can use up and recharge.
**Simple:** Standing up on the pedals for a hard sprint: fast, but you can't keep it up.

### boat handling (buoyant vehicle movement)
**Meaning:** Movement for watercraft: buoyancy at several points follows the waves, drag replaces tire grip and steering responds slowly and mostly while moving. It needs wider turns and more open routes than cars.
**Usage:** "Sample buoyancy at four corners so the boat actually pitches on waves."
**Related:** buoyancy, water physics, vehicle physics, drag
**Plain:** How boats float, drift and turn in a game, which is slower and looser than driving.
**Simple:** Turning a canoe: you keep gliding forward for a while before the new direction takes hold.

### mount stamina (riding)
**Meaning:** A limited meter on a rideable animal that drains while galloping or jumping and refills at slower pace. It stops constant top speed and gives travel a light resource decision.
**Usage:** "Don't drain mount stamina in towns or on roads, it only annoys people."
**Related:** stamina system, mount, fast travel, resource meter
**Plain:** Your riding animal gets tired if you make it run flat out for too long.
**Simple:** A horse can gallop for a stretch, then needs to slow to a trot and catch its breath.

### recall (return to base)
**Meaning:** An ability that teleports a character to base or a home point after a channeled delay that can be interrupted by damage. Common in MOBAs, it adds a timing risk to healing and shopping.
**Usage:** "Their mid is recalling, push the tower now."
**Related:** MOBA, channeling, fast travel, cooldown
**Plain:** A move that sends you home after a short wait, as long as nobody interrupts you.
**Simple:** Calling a ride home: it takes a moment to arrive, and if you get pulled away you must call again.

### portal movement (linked portals)
**Meaning:** Two connected openings where entering one makes you exit the other, keeping or rotating your velocity. The game must transform position, direction and camera and often renders the view through the portal.
**Usage:** "Rotate the velocity by the exit portal's orientation, or you fly out sideways."
**Related:** teleportation, render texture, quaternion, momentum-based movement
**Plain:** Step into one doorway and come out of another somewhere else, still moving.
**Simple:** A mail chute that drops a ball in the cellar and sends it out of a wall upstairs at the same speed.

### size change (shrink and grow)
**Meaning:** An ability that scales the character to fit through gaps, press heavy switches or reach new places. Collision, camera, speed, jump and physics mass all need adjusting, and growing requires enough free space.
**Usage:** "Block regrowing under low ceilings, or you end up stuck inside the geometry."
**Related:** character controller, collision detection, ability gating, environmental puzzle
**Plain:** Making your character tiny or huge to get into places or solve puzzles.
**Simple:** Small enough to slip through a mouse hole, but you can't become big again while still inside it.

### burrowing and phasing (pass through terrain)
**Meaning:** Abilities that let a character travel underground or through solid objects for a while. The game switches off selected collisions, shows where the character is and makes sure it reappears in a valid spot.
**Usage:** "If the burrow ends inside a rock, push the mole out to the last free point."
**Related:** noclip movement (ghost movement), collision layers, ability gating, out of bounds
**Plain:** A power to dig under things or slip through walls.
**Simple:** A mole goes under the fence instead of around it, but has to come up on open ground.

### movement tech (advanced movement)
**Meaning:** Skilled techniques that combine or exploit movement rules to go faster or farther, such as cancels and momentum tricks. Some are designed, others discovered by players, and developers must decide whether to keep them.
**Usage:** "That wall cancel is movement tech now, patching it out will upset the speedrunners."
**Related:** animation canceling, bunny hopping, speedrunning, emergent gameplay
**Plain:** Clever ways of moving that expert players learn and practice.
**Simple:** Like taking stairs two at a time while swinging around the banister: same stairs, far quicker once mastered.

### auto-run (run lock)
**Meaning:** A toggle that keeps the character moving forward without holding a key or stick, used for long journeys and as an accessibility aid. Any backward input or opening combat normally cancels it.
**Usage:** "Bind auto-run, nobody wants to hold the stick across the whole desert."
**Related:** accessibility options, click to move, input remapping, fast travel
**Plain:** A switch that makes your character keep running so your hand can rest.
**Simple:** Cruise control in a car: it keeps going until you take over again.
