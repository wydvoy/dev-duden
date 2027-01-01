### coyote time (ledge grace period)
**Meaning:** A short window after leaving a ledge in which a jump still counts as grounded. It hides the gap between what the player saw and what the physics step recorded.
**Usage:** "We added 100 ms of coyote time and the "my jump didn't register" reports stopped."
**Related:** jump buffering, ledge forgiveness, input buffering, perceived latency
**Plain:** For a brief moment after running off a ledge, the game still lets the character jump. This covers the gap between what the player saw and what the game recorded.
**Simple:** Your character runs a step past the cliff edge, you press jump a blink late, and they still leap instead of falling.

### hitstop (hit pause, hit lag)
**Meaning:** A brief freeze or slowdown of attacker and target at the moment of contact, usually 50 to 150 ms, that makes an impact read as heavy.
**Usage:** "Light attacks get 3 frames of hitstop, the hammer gets 9, and now you can feel the difference."
**Related:** impact frame, screen shake, weight, animation cancelling
**Plain:** At the moment a hit lands, the attacker and target briefly freeze or slow down, which makes the blow feel heavy.
**Simple:** A hammer smashes into a monster and both freeze for a split second before the monster flies back. The hit feels powerful.

### impact frame
**Meaning:** A single exaggerated frame at the moment of contact, such as a flash, inverted colours or an extreme pose, that sells the force of a hit.
**Usage:** "The impact frame is one white silhouette on contact, then hitstop holds the pose."
**Related:** hitstop, squash and stretch, telegraphing, juice
**Plain:** A single exaggerated picture shown at the instant of a hit, such as a flash, swapped colours or an extreme pose, to make the blow feel forceful.
**Simple:** When the punch connects, the screen flashes white for one instant with both fighters in outline, then play continues.

### jump buffering
**Meaning:** Storing a jump press made shortly before landing and executing it on the first grounded frame.
**Usage:** "With 120 ms of jump buffering the player can chain hops without frame-perfect timing."
**Related:** coyote time, input buffering, variable jump height
**Plain:** If the player presses jump just before landing, the game remembers it and performs the jump the moment the character touches the ground.
**Simple:** You tap jump slightly before your character lands. Instead of ignoring it, they bounce right back up the instant their feet touch.

### input buffering (action queueing)
**Meaning:** Remembering an input that arrives while the character cannot act yet and running it as soon as the current action allows.
**Usage:** "The dodge was dropped during recovery frames, so we buffer the last input for 150 ms."
**Related:** jump buffering, animation cancelling, input-to-photon latency
**Plain:** If the player presses a button while the character is still busy, the game remembers it and performs that action as soon as the current one allows.
**Simple:** You press dodge while your knight is still finishing a sword swing. The swing ends and the knight rolls away immediately.

### screen shake (trauma-based shake)
**Meaning:** Short procedural camera displacement after an event. The trauma model stores one decaying value from 0 to 1 and shakes by its square or cube, so small hits stay subtle and stacked hits grow.
**Usage:** "Every explosion adds 0.4 trauma, and the shake uses trauma squared with Perlin noise."
**Related:** hitstop, camera damping, motion comfort, juice
**Plain:** The camera jitters briefly after an event. Each hit adds to a shake level that fades over time, and the shake grows faster than that level, so small hits stay gentle and stacked ones feel big.
**Simple:** One small bump barely wobbles the screen, but three explosions in a row rattle it hard, and it calms down a moment later.

### camera look-ahead (camera lead)
**Meaning:** Shifting the camera toward the direction of movement or aim so the player sees more of what is coming.
**Usage:** "At sprint speed the camera leads by three metres, so obstacles enter the frame earlier."
**Related:** camera damping, readability, motion comfort
**Plain:** The camera shifts ahead in the direction the player is moving or aiming, so they see more of what is coming.
**Simple:** Your racer speeds to the right, and the view slides a little ahead of the car so you spot the next wall sooner.

### camera damping (camera smoothing)
**Meaning:** Moving the camera toward its target over time with a spring or exponential decay instead of snapping. It should be frame-rate independent.
**Usage:** "Use a critically damped spring for the follow camera, because the plain lerp changes with frame rate."
**Related:** camera look-ahead, easing curves, motion comfort
**Plain:** The camera glides toward where it should be over time instead of jumping there instantly. It should move the same way whether the game runs fast or slow.
**Simple:** Your character turns a corner and the camera follows smoothly behind, like a cameraperson walking, instead of jerking into place.

### acceleration curve
**Meaning:** The function that maps time or current speed to acceleration when input starts. It decides whether a character feels instant, floaty or heavy.
**Usage:** "The acceleration curve reaches top speed in 80 ms on foot and in 900 ms in the truck."
**Related:** deceleration curve, weight, turn rate, air control
**Plain:** The rule for how quickly a character speeds up after the player starts pressing a direction. It decides whether movement feels instant, floaty or heavy.
**Simple:** Press right: the ninja hits full speed instantly, while the heavy truck slowly builds up speed before it's racing along.

### deceleration curve (friction curve)
**Meaning:** The function that slows a body after input stops or reverses. It is tuned separately from acceleration because stopping precision matters more than starting speed.
**Usage:** "Doubling ground friction on reversal fixed the ice-skating feel without touching top speed."
**Related:** acceleration curve, friction coefficient, momentum preservation
**Plain:** The rule for how a character slows down after the player lets go or reverses direction. It is tuned separately from speeding up, because stopping exactly where intended matters more.
**Simple:** Let go of the stick and your runner stops in one short step, instead of sliding on like they're on ice.

### air control
**Meaning:** How strongly input can change horizontal velocity while airborne, usually as a fraction of ground acceleration.
**Usage:** "Air control is 60 percent of ground control, enough to correct a jump but not to turn around."
**Related:** variable jump height, fast fall, momentum preservation
**Plain:** How much the player can change a character's sideways movement while in the air, usually weaker than on the ground.
**Simple:** Mid-jump, you nudge the stick and your character drifts a little left to land on the platform, but can't fully turn around.

### variable jump height
**Meaning:** Making the jump higher the longer the button is held, normally by cutting upward velocity or raising gravity on release.
**Usage:** "Releasing early multiplies upward velocity by 0.5, which gives us variable jump height."
**Related:** apex hang, fast fall, jump buffering
**Plain:** The longer the player holds the jump button, the higher the character jumps. Letting go early cuts the upward movement short.
**Simple:** A quick tap makes the frog hop over a pebble. Holding the button longer sends it high enough to clear a fence.

### apex hang (gravity modulation)
**Meaning:** Lowering gravity near the top of a jump so the player gets a moment to aim the landing.
**Usage:** "Below 1 m/s of vertical speed we halve gravity, and that apex hang makes platforming readable."
**Related:** variable jump height, fast fall, air control
**Plain:** Gravity is weakened near the top of a jump, so the character floats a moment and the player has time to aim the landing.
**Simple:** At the peak of its jump, the cat hangs in the air for a heartbeat, giving you time to line up the landing.

### fast fall
**Meaning:** Raising downward gravity or speed on the way down, always or on input, so jumps feel snappy instead of floaty.
**Usage:** "Falling uses 1.8 times gravity, and holding down triggers a stronger fast fall."
**Related:** apex hang, variable jump height, air control
**Plain:** The character falls faster than it rises, either always or when the player presses down, so jumps feel quick and snappy instead of floaty.
**Simple:** Your character pops up, then drops back down quickly. Press down mid-air and it plunges even faster to the ground.

### corner correction (corner nudge)
**Meaning:** Pushing a character sideways by a few pixels or centimetres when it clips a corner, so a near miss becomes a success.
**Usage:** "Corner correction shifts the player up to 4 pixels when the head bumps a ceiling edge."
**Related:** ledge forgiveness, coyote time, collision margin
**Plain:** When a character barely clips a corner, the game nudges it sideways a tiny bit so the near miss becomes a success.
**Simple:** You jump and your hero's head just grazes a ceiling edge. The game slides them over slightly, and they sail up onto the ledge.

### ledge forgiveness (edge forgiveness)
**Meaning:** Accepting a grab, landing or step that misses the edge by a small tolerance.
**Usage:** "The grab box is larger than the hand mesh, so ledge forgiveness covers about 15 cm."
**Related:** corner correction, coyote time, step offset
**Plain:** The game accepts a grab, landing or step that misses an edge by a small amount, instead of counting it as a failure.
**Simple:** Your climber reaches for a ledge and falls a hair short, but their hand still catches it and they pull themselves up.

### step offset (step-up height)
**Meaning:** The maximum height a character controller climbs without a jump, so kerbs and stairs do not block movement.
**Usage:** "Step offset is 0.35 m, and the camera smooths the vertical pop."
**Related:** slope handling, character controller, camera damping
**Plain:** The highest step a character can walk up without jumping, so curbs and stairs don't block movement.
**Simple:** Your character walks up a staircase and over a sidewalk curb without stopping, but a waist-high wall still blocks them.

### slope handling
**Meaning:** The rules for moving on inclines: projecting velocity onto the surface, limiting the walkable angle, staying grounded downhill and sliding when it is too steep.
**Usage:** "Without ground snapping in the slope handling, the character bounced down every hill."
**Related:** step offset, character controller, contact normal
**Plain:** Rules for moving on hills: following the ground's angle, limiting how steep is walkable, staying on the ground going downhill, and sliding when it's too steep.
**Simple:** Your character walks smoothly down a grassy hill without bouncing, but on a steep icy slope they slide back down.

### animation cancelling (cancel window)
**Meaning:** Letting a new action interrupt the remaining frames of the current one at defined points, so control returns before the animation ends.
**Usage:** "The reload can be cancelled into a sprint until the magazine is in, then it commits."
**Related:** input buffering, hitstop, animation state graph
**Plain:** At set moments, a new action can cut off the rest of the current animation, so the player gets control back before the animation finishes.
**Simple:** Your soldier starts reloading, you press sprint, and they stop and run. Once the new magazine is clicked in, it's too late to cancel.

### procedural animation
**Meaning:** Motion computed at run time from rules, physics or inverse kinematics instead of played from authored clips.
**Usage:** "The spider has no walk cycle, its legs are procedural animation driven by foot targets."
**Related:** procedural walk cycle, foot planting, active ragdoll
**Plain:** The character's movements are calculated as the game runs, using rules or physics. This differs from playing back pre-recorded animations, like a video.
**Simple:** A character runs across the screen. As the ground slopes, its legs adjust their steps automatically.

### active ragdoll (physical animation)
**Meaning:** A ragdoll whose joints use motors to follow an animation pose, so the body reacts to forces and still tries to act.
**Usage:** "The active ragdoll stumbles when pushed and recovers because the motors keep chasing the run pose."
**Related:** ragdoll, procedural animation, joints
**Plain:** A floppy physics body whose joints use small motors to follow an animation pose, so it reacts to pushes but keeps trying to act.
**Simple:** Push a running character and they stumble, arms flailing, then catch their balance and keep running.

### juice (game juice)
**Meaning:** The sum of small, redundant responses to an action, such as particles, sound, shake and scale pops, that makes a simple interaction satisfying.
**Usage:** "The mechanic works with grey boxes, so now we can add juice without hiding a weak core."
**Related:** feedback layering, screen shake, hitstop, squash and stretch
**Plain:** Many small, overlapping reactions to an action, such as sparks, sounds, shakes and quick size pops, that make even a simple interaction feel satisfying.
**Simple:** Breaking a block: it pops bigger, shatters into sparkles, makes a crunchy sound and the screen wiggles. It just feels good.

### feedback layering
**Meaning:** Answering one action on several senses at once, for example animation, sound and vibration, each carrying part of the message.
**Usage:** "With feedback layering the player still knows the shot landed when the sound is off."
**Related:** juice, haptics, readability, accessibility
**Plain:** Responding to one action through several senses at once, like animation, sound and vibration, each carrying part of the message.
**Simple:** Your shot hits: the enemy flinches, there's a thud and the controller buzzes. With the sound muted, you still know it landed.

### haptics (rumble, vibration feedback)
**Meaning:** Touch feedback from motors or actuators, described by strength, frequency and duration and synchronised with picture and sound.
**Usage:** "Use a sharp 20 ms haptic tick for each detent and a low rumble for the engine."
**Related:** adaptive triggers, feedback layering, LFE channel
**Plain:** Touch feedback from tiny motors in a device, set by how strong, how fast and how long it buzzes, and timed to match what you see and hear.
**Simple:** Driving a game car: the controller rumbles low for the engine and gives a sharp little tick as you shift gears.

### adaptive triggers
**Meaning:** Controller triggers with software-controlled resistance, so a pull can feel stiff, notched or released at a set point.
**Usage:** "The bow uses adaptive triggers: resistance rises with draw distance and drops on release."
**Related:** haptics, feedback layering, input dead zone
**Plain:** Controller triggers whose resistance the game can change, so pulling them can feel stiff, bumpy, or suddenly give way at a set point.
**Simple:** Drawing a bow in a game, the trigger gets harder to pull the further back you go, then goes slack when you let fly.

### aim assist (reticle friction, aim magnetism)
**Meaning:** Help for imprecise input: slowing the cursor near a target, pulling it along with target movement or enlarging the hit area.
**Usage:** "Aim assist slows the stick by 40 percent inside the target cone but never moves the reticle on its own."
**Related:** response curve, input dead zone, turn rate
**Plain:** Help for imprecise aiming: the cursor slows near a target, follows a moving target a bit, or the target's hit area is made larger.
**Simple:** Aiming with a thumbstick, your crosshair slows down as it passes over an enemy, so it's easier to stop right on them.

### input dead zone (stick dead zone)
**Meaning:** The range around the resting position of an analogue input that is treated as zero to hide drift and noise. The remaining range is rescaled so movement starts smoothly.
**Usage:** "We use a radial dead zone of 12 percent and rescale the rest, otherwise slow walking is impossible."
**Related:** stick response curve, aim assist, haptics
**Plain:** A small area around a stick's resting spot that the game treats as 'no movement' to hide wobble and drift. The rest of the stick's range is stretched so movement starts smoothly.
**Simple:** An old controller stick leans slightly when untouched. Your character stays still anyway, and still starts walking slowly once you push.

### stick response curve (input response curve)
**Meaning:** The mapping from raw analogue input to game input after the dead zone, often exponential to give precision near the centre.
**Usage:** "An exponent of 1.7 on the stick response curve makes small aim corrections easy."
**Related:** input dead zone, turn rate, aim assist
**Plain:** The rule that turns how far you push a stick into how much the game moves, often gentle near the centre and stronger at the edge for precise small adjustments.
**Simple:** Nudging the stick slightly moves your aim just a hair. Pushing it all the way swings the view quickly.

### turn rate (sensitivity curve)
**Meaning:** The speed at which view or body rotates for a given input, often with extra acceleration at full deflection.
**Usage:** "Turn rate ramps up after 200 ms at full stick, so you can spin fast and still aim."
**Related:** stick response curve, acceleration curve, motion comfort
**Plain:** How fast the view or character turns for a given stick push, often speeding up further when the stick is held fully over.
**Simple:** Hold the stick all the way and your view starts turning, then spins faster, letting you whip around but still aim gently.

### readability (gameplay readability)
**Meaning:** How quickly a player can tell what something is, what it is doing and what it will do next, under real play conditions.
**Usage:** "Readability dropped when we added foliage, so enemies now get a rim light."
**Related:** telegraphing, silhouette detail, visual hierarchy
**Plain:** How quickly a player can tell what something is, what it's doing and what it will do next, during real play.
**Simple:** In a busy jungle level, an enemy glows with a bright outline, so you instantly spot it among the leaves.

### telegraphing (attack tell)
**Meaning:** Showing an upcoming action early enough for the player to react, through pose, sound, light or ground markers.
**Usage:** "The slam is telegraphed for 600 ms, which is fair at our measured reaction times."
**Related:** readability, anticipation, risk versus reward
**Plain:** Showing an upcoming action early enough for the player to react, through pose, sound, light or marks on the ground.
**Simple:** The giant raises its club high and growls, and a red circle appears on the ground. You have time to roll away.

### weight (game feel)
**Meaning:** The impression that an object has mass, created by acceleration, anticipation, follow-through, sound and camera response instead of by the physics mass value.
**Usage:** "The mech had no weight until we delayed the torso and added ground dust to each step."
**Related:** hitstop, acceleration curve, anticipation, feedback layering
**Plain:** The feeling that something is heavy, created through how it speeds up, winds up, follows through, sounds and moves the camera, rather than through its actual physics number.
**Simple:** A giant robot takes a step: its body lags a moment, dust puffs up, a deep thud sounds, and the screen trembles.

### momentum preservation
**Meaning:** Keeping built-up velocity across jumps, slides, landings and state changes instead of resetting it.
**Usage:** "Momentum preservation through the slide is what makes speedrunning this level fun."
**Related:** air control, deceleration curve, mastery curve
**Plain:** Keeping the speed a character has built up through jumps, slides, landings and other moves, instead of resetting it to zero.
**Simple:** A skater speeds down a ramp, jumps, lands and slides along a rail without slowing, carrying all that speed forward.

### responsiveness (input responsiveness)
**Meaning:** How quickly and directly the game shows a reaction to input; it comes from low input latency, a visible response on the first frame and no long wind-ups on common actions.
**Usage:** "Jump feels mushy because nothing moves for 80 ms; start the squash on the first frame."
**Related:** input buffering, animation cancelling, input latency with temporal methods and frame generation, weight
**Plain:** How quickly and directly the game reacts to a button press. It comes from little delay, something visible right away and no long wind-ups on common actions.
**Simple:** You tap jump and your character instantly crouches to spring, rather than standing still for a moment before anything happens.

### invincibility frames (i-frames)
**Meaning:** A short window, counted in frames or seconds, during which a character cannot be damaged, typically during a dodge roll or right after being hit. Tuning their length is a key part of combat feel.
**Usage:** "The roll has 12 i-frames at 60 fps, which feels too forgiving for this boss."
**Related:** hitbox and hurtbox, damage system, hitstop (hit pause, hit lag), health system
**Plain:** A brief moment in a game where your character can't be hurt, such as while dodging or just after being hit.
**Simple:** Like a playground game of tag where you're safe for a second after being tagged.

### linear interpolation (lerp, inverse lerp, remap)
**Meaning:** Blending between two values by a factor t: a + (b − a) × t, where t = 0 gives a and t = 1 gives b. Inverse lerp finds t from a value, and remap combines both to map one range onto another.
**Usage:** "Lerp the camera toward the target with a time-corrected factor so it's frame-rate independent."
**Related:** tweening, slerp, easing curves (bezier tangents), delta time
**Plain:** A simple way to find a value part of the way between two others, for example 30 percent of the way from 0 to 100.
**Simple:** Like mixing paint: halfway between white and red gives a pink right in the middle.

### respawn (death and respawn)
**Meaning:** Bringing a player or entity back into the world after death or removal, with rules for delay, location such as checkpoints or spawn points, state reset and temporary protection.
**Usage:** "Give two seconds of spawn protection after respawn so players aren't camped."
**Related:** checkpoint, health system, spawn point, invincibility frames
**Plain:** Bringing a character back into the game after it is defeated, usually at a set starting spot after a short wait.
**Simple:** Like a dodgeball player who is knocked out, waits a moment on the side, then rejoins from the back line.

### tweening (tween)
**Meaning:** Programmatically animating a value from a start to an end over a duration using an easing function, commonly for UI, cameras and juicy feedback. Tween libraries chain, delay and cancel these animations.
**Usage:** "Tween the coin counter's scale up and back with an elastic ease when a coin lands."
**Related:** linear interpolation, easing curves (bezier tangents), keyframe animation, game juice
**Plain:** Making something smoothly change, like sliding, growing or fading, from one state to another over a set time, set up in code.
**Simple:** Like a dimmer that slowly brings the lights down instead of a switch that clicks them off.

### easing functions (ease-in, ease-out, Penner easing)
**Meaning:** Standard mathematical curves, such as quad, cubic, sine, back, elastic and bounce, that remap linear progress from 0 to 1 into accelerating or decelerating motion, used by tween libraries to make UI and gameplay movement feel natural.
**Usage:** "Use easeOutBack on the popup scale so it overshoots slightly and settles."
**Related:** tweening (tween), easing curves (bezier tangents), linear interpolation (lerp, inverse lerp, remap), juice (game juice)
**Plain:** Ready-made speed patterns for movement, so things start slowly and speed up, or slow down gently as they arrive, instead of moving at a constant speed.
**Simple:** Like a car that pulls away gently and brakes smoothly, instead of jumping to full speed and stopping dead.

### frame data (startup, active, recovery frames)
**Meaning:** The per-move timing of an attack measured in frames: startup before the hit can connect, active frames when the hitbox is live, and recovery afterwards, which together determine frame advantage on hit or block in fighting and action games.
**Usage:** "Jab is four frames startup and plus two on block, so it should beat their six-frame button."
**Related:** fighting game, hitbox and hurtbox, animation cancelling (cancel window), hitstop (hit pause, hit lag)
**Plain:** The exact timing of each attack, counted in screen updates: how long it takes to wind up, how long it can hit, and how long you're stuck afterwards.
**Simple:** Like a boxer's punch: the wind-up, the moment it lands, and the moment their guard is down afterwards.

### knockback
**Meaning:** An impulse or scripted displacement applied to a character or object when hit, pushing it away from the source, often scaled by damage or weight and combined with hitstun, to communicate impact and create spacing.
**Usage:** "Heavy attacks get triple knockback so enemies fly far enough to break the combo."
**Related:** hitstop (hit pause, hit lag), impulse, screen shake (trauma-based shake), weight (game feel)
**Plain:** When a character gets hit and is pushed backwards, showing how strong the hit was.
**Simple:** Like being bumped by a big wave: the harder it hits, the further you stumble back.

### lock-on targeting (target lock, Z-targeting)
**Meaning:** A combat mechanic that locks the camera and the character's facing onto a selected enemy, so movement strafes around it and attacks aim at it automatically, with input to switch between nearby targets.
**Usage:** "Lock-on should prefer the enemy closest to screen center, not the closest in world space."
**Related:** third-person camera (spring arm, camera boom), aim assist (reticle friction, aim magnetism), target selection, camera damping (camera smoothing)
**Plain:** A button that makes the camera and your character keep facing one chosen enemy, so you can circle and attack it easily.
**Simple:** Like a spotlight operator who keeps the light fixed on one actor no matter where they walk.

### smooth damp (critically damped spring)
**Meaning:** A frame-rate independent smoothing function that moves a value toward a target like a critically damped spring, using a stored velocity and a smooth time so it arrives quickly without overshoot; common for cameras and UI followers.
**Usage:** "Replace the lerp with SmoothDamp, the camera jitters when the frame rate drops."
**Related:** camera damping (camera smoothing), linear interpolation (lerp, inverse lerp, remap), spring damper, delta time
**Plain:** A way to make something glide smoothly to where it should be, slowing as it arrives without bouncing past, no matter how fast the game runs.
**Simple:** Like a well-tuned door closer: the door swings shut quickly and stops gently without slamming or bouncing.

### time scale (slow motion, bullet time, time dilation)
**Meaning:** A global or per-object multiplier on delta time that slows down, speeds up or pauses simulation; used for slow-motion effects, pause menus and hitstop, with care for physics steps, audio pitch and UI that should keep running.
**Usage:** "Set time scale to 0.2 for the finishing move, but run the UI on unscaled time."
**Related:** delta time, hitstop (hit pause, hit lag), fixed timestep, unscaled time
**Plain:** A setting that speeds up or slows down how fast time passes in the game, used for slow-motion moments or pausing.
**Simple:** Like the slow-motion replay in sport: the action is the same, it just plays slower so you can see it.

### double jump and dash (air dash)
**Meaning:** Common movement extensions in platformers and action games: a double jump allows a second jump in mid-air, and a dash is a short, fast burst in a direction, often with a cooldown and brief invulnerability.
**Usage:** "Reset the air dash on wall contact, otherwise the double jump plus dash route is impossible."
**Related:** variable jump height, air control, invincibility frames (i-frames), coyote time (ledge grace period)
**Plain:** Two common moves in action games: jumping again while already in the air, and a quick burst of speed in one direction.
**Simple:** Like pushing off a floating step mid-jump, or a sudden sprint burst to dodge a ball.

### animation-driven vs code-driven movement
**Meaning:** Whether the animation's root motion or the game's code decides how a character moves. Animation-driven looks grounded, while code-driven reacts faster and is simpler online.
**Usage:** "Keep walking code-driven and use root motion only for attacks."
**Related:** root motion, in-place animation, responsiveness, foot planting / foot locking
**Plain:** Does the picture lead the movement, or does the code?
**Simple:** Dancing to the music, or having the music follow your feet.

### backwards walk bug (reversed walk cycle)
**Meaning:** An animation fault in which the legs step the opposite way to the movement, caused by a mirrored axis, a negative playback speed or a model facing the wrong direction.
**Usage:** "The farmer moonwalks; the model faces plus Z, so rotate it 180 degrees at import."
**Related:** walk cycle and run cycle, Y-up vs Z-up, stride scaling and foot sliding, animation clip
**Plain:** The legs walk one way while the body goes the other.
**Simple:** Moonwalking by accident.

### squash on landing (landing recovery)
**Meaning:** A short compression of the body, a dip of the camera, dust and sound when a character touches down, scaled by fall speed. It gives jumps weight without taking control away.
**Usage:** "Scale the landing squash by fall speed, a small hop shouldn't kick up dust."
**Related:** squash and stretch, weight, step events, camera damping
**Plain:** The body dips for a moment when it lands.
**Simple:** Bending your knees after jumping off a wall.

### game polish checklist (polish pass list)
**Meaning:** A list of the small things that separate a prototype from a finished game: sounds for every action, transitions, empty states, pause, settings, error cases and first and last minutes.
**Usage:** "Go through the polish checklist: there's still no sound on the back button."
**Related:** art pass, juice, vertical slice, quality of life feature
**Plain:** A list of small details to check before a game feels finished.
**Simple:** Checking for toothpaste on your shirt before the interview.

### visual feedback
**Meaning:** On-screen response showing that an action registered and what it did, such as a flash, particles, animation, number or changed button state. Without it players repeat inputs or think the game is broken.
**Usage:** "There's no visual feedback when the door is locked, people just keep pressing."
**Related:** game feel, hit marker, particle effect, audio feedback
**Plain:** The game shows you that something happened when you did something.
**Simple:** A lift button lights up when pressed, so you don't jab it five more times.

### audio feedback (confirmation sound)
**Meaning:** A sound confirming an input or result, such as a click on a menu, a chime on pickup or a thud on a hit. Slight pitch variation keeps repeated sounds from grating.
**Usage:** "Randomize the pitch on the coin sound, it gets annoying fast."
**Related:** sound effect, game feel, visual feedback, audio cue
**Plain:** A noise that tells you the game heard you.
**Simple:** The beep at a shop checkout tells you the item scanned without looking.

### time freeze on kill (kill slow-mo)
**Meaning:** Pausing or slowing the game for a fraction of a second when a notable kill happens, to emphasize it. It should be rare and short, and online games can only fake it locally.
**Usage:** "Slow motion on every kill gets old, keep it for the last enemy of the wave."
**Related:** hitstop, time scale, kill cam, game feel
**Plain:** The action slows for an instant so you can savor an important moment.
**Simple:** A sports replay slows down just as the winning ball goes in.

### screen flash
**Meaning:** Briefly tinting or whitening the whole screen to mark a big event such as an explosion or damage. Rapid or intense flashing can trigger seizures in photosensitive people, so limit it and offer an option to reduce it.
**Usage:** "Turn the white screen flash into a soft fade and add it to the reduce flashing setting."
**Related:** photosensitivity, post-processing, visual feedback, vignette on damage
**Plain:** The whole picture lights up for a moment to show something big happened.
**Simple:** A camera flash gets your attention at once, and many of them in a row are unpleasant or even dangerous.

### vignette on damage (low-health vignette)
**Meaning:** A red or dark tint around the screen edges that shows the player has been hurt or is near death, often pulsing with low health. It must stay readable without hiding the action.
**Usage:** "The low-health vignette is so thick I can't see who's shooting me."
**Related:** damage indicator, HUD, screen flash, health regeneration
**Plain:** The edges of the screen turn red or dim to warn you that you're badly hurt.
**Simple:** A warning light around the dashboard's rim that you notice without looking straight at it.

### recoil feedback (weapon kick)
**Meaning:** What the player sees, hears and feels when a weapon fires: gun animation, camera kick, muzzle flash, sound and vibration. It can be separate from the actual change in aim, so it can feel strong without hurting accuracy.
**Usage:** "Add more visual kick to the pistol without moving the crosshair."
**Related:** gunplay, recoil pattern, muzzle flash, controller vibration pattern
**Plain:** The jolt and bang that make firing feel powerful.
**Simple:** A toy cap pistol with a loud snap feels stronger than a silent one, though both aim the same.

### controller vibration pattern (rumble curve)
**Meaning:** The strength, frequency and duration of controller vibration over time for an event, such as a sharp tick for a click or a fading rumble for an explosion. Players need an intensity setting or off switch.
**Usage:** "Make the rumble curve spike on impact and decay fast, not buzz for a full second."
**Related:** haptic feedback, rumble, adaptive triggers, game feel
**Plain:** How the controller shakes in your hands, and for how long, to match what happens in the game.
**Simple:** A gentle tap on the shoulder and a long shake say very different things.

### recovery animation (end lag)
**Meaning:** The part of an action after its effect has happened, such as pulling a sword back after a swing, during which the character can't freely act again. Longer end lag makes a move riskier, and shorter or cancelable recovery makes it feel snappier.
**Usage:** "The heavy slash needs more end lag, right now you can spam it with no risk at all."
**Related:** frame data (startup, active, recovery frames), animation cancelling (cancel window), telegraphing (attack tell)
**Plain:** The short moment after a move when your character is still finishing it and can't do anything else. Big moves usually leave you stuck longer.
**Simple:** After throwing a bowling ball you need a moment to straighten up before you can pick up the next one.

### snappy vs floaty controls
**Meaning:** Two opposite ways movement can feel. Snappy controls reach full speed, stop and turn almost at once, while floaty controls react slowly, drift and hang in the air. Developers tune acceleration, friction and gravity to place a character between the two.
**Usage:** "Testers say the jump feels floaty, so let's raise gravity on the way down and shorten the slide when you stop."
**Related:** acceleration curve, deceleration curve (friction curve), responsiveness (input responsiveness), apex hang (gravity modulation)
**Plain:** Snappy means the character does exactly what you press right away. Floaty means it feels slow and drifty, like it weighs very little.
**Simple:** A shopping cart on a smooth floor keeps rolling after you let go. A drawer with a catch stops right where you push it.

### input lenience (forgiveness mechanics)
**Meaning:** Hidden tolerance that accepts input that is slightly early, late or inaccurate, such as letting a jump work just after leaving a ledge. It narrows the gap between what the player meant and what the strict simulation would do.
**Usage:** "Add a bit of lenience on the wall jump, people swear they pressed it in time."
**Related:** coyote time (ledge grace period), jump buffering, corner correction (corner nudge), buffer window (input window)
**Plain:** The game quietly helps when you're a tiny bit off with your timing or aim, so failing feels fair instead of picky.
**Simple:** A shop that closes at six still lets you in when you reach the door a few seconds late.

### buffer window (input window)
**Meaning:** The span of time, usually counted in frames or milliseconds, during which a button press made too early is remembered and carried out as soon as the action becomes possible. Too short a window drops inputs, and too long a window triggers actions the player no longer wants.
**Usage:** "Bump the buffer window to eight frames, the combo keeps dropping when you press attack a bit early."
**Related:** input buffering (action queueing), jump buffering, animation cancelling (cancel window)
**Plain:** A short period in which the game remembers a button you pressed too soon and does the action when it can.
**Simple:** You press the elevator button while the doors are still closing, and the elevator remembers it and goes there next.

### just-frame input
**Meaning:** An input that only counts when it lands on one exact frame, often giving a stronger version of a move. The term comes from fighting games, where it rewards practiced players, and it asks for far more precision than a normal input window.
**Usage:** "The powered-up uppercut is a just-frame, so don't widen the window or it loses its point."
**Related:** frame data (startup, active, recovery frames), buffer window (input window), fighting game (versus fighter)
**Plain:** A move you only get if you press the button at exactly the right instant, a tiny fraction of a second.
**Simple:** Like clapping at the very moment a ball you dropped hits the floor, not a blink before or after.

### simultaneous press tolerance (chord leniency)
**Meaning:** A short grace period that treats two or more buttons pressed at slightly different moments as one combined input, since people rarely hit them on the same frame. The game may wait a few frames before deciding whether a single or a combined action was meant.
**Usage:** "Throws are punch plus kick, so give it a couple of frames of chord leniency or you'll get a jab instead."
**Related:** input lenience (forgiveness mechanics), buffer window (input window), responsiveness (input responsiveness)
**Plain:** When a move needs two buttons at once, the game still accepts them if one comes a split second after the other.
**Simple:** A duet still sounds like it started together even if one singer begins a hair before the other.

### auto-target (soft targeting)
**Meaning:** A system that turns or nudges an attack toward a likely enemy without the player locking on. It usually picks the target by distance, facing and stick direction, so melee swings and shots connect more often while the player stays in control.
**Usage:** "Soft targeting should prefer whoever the stick is pointing at, not just the closest enemy."
**Related:** aim assist (reticle friction, aim magnetism), lock-on targeting (target lock, Z-targeting), input lenience (forgiveness mechanics)
**Plain:** The game gently turns your attack toward the enemy you probably meant to hit, so you don't swing at thin air.
**Simple:** A waiter sees you roughly waving toward the water jug and hands you the jug, without you pointing exactly.

### magnetism for pickups (item vacuum)
**Meaning:** Behavior that pulls coins, ammo or experience gems toward the player once they come within a certain radius. It saves the player from lining up exactly with each item and gives a pleasing rush when many arrive at once.
**Usage:** "Make the pickup radius an upgrade, and accelerate the gems so they don't trail behind you forever."
**Related:** juice (game juice), survivors-like (bullet heaven, horde survivor), easing functions (ease-in, ease-out, Penner easing)
**Plain:** Items close to your character fly to you on their own, so you don't have to walk over every single one.
**Simple:** Running a magnet over spilled paper clips: you only need to get near them and they jump up to it.

### physics toy (fiddle factor)
**Meaning:** An object or system that is fun to poke, throw, stretch or stack with no goal or reward attached. Designers use such toys to test whether interaction is enjoyable by itself, and scatter them in menus and levels so players have something to fiddle with.
**Usage:** "The rope bridge has no purpose, but every playtester spent a minute bouncing on it, so it stays."
**Related:** juice (game juice), active ragdoll (physical animation), find the fun
**Plain:** Something in a game that is enjoyable just to play around with, even though it doesn't help you win.
**Simple:** Popping bubble wrap: there is no score, yet people keep doing it because it feels good in the fingers.

### satisfying destruction (debris feedback)
**Meaning:** The mix of breaking pieces, dust, sound, shake and timing that makes smashing an object feel forceful. Objects are often swapped for pre-cut fragments that fly away from the hit and are cleaned up shortly after to save performance.
**Usage:** "The crates just vanish right now, give them some splinters flying away from the hit and a crunchy sound."
**Related:** juice (game juice), screen shake (trauma-based shake), hitstop (hit pause, hit lag), feedback layering
**Plain:** When you break something in a game, pieces fly and sounds crash so that it feels like you really smashed it.
**Simple:** Knocking down a tower of wooden blocks is fun because of the clatter and the blocks rolling everywhere.

### number go up (visible growth)
**Meaning:** Informal name for the pleasure of watching values such as damage, currency or level keep rising. Games lean on it by showing numbers, bars and totals clearly and by letting upgrades raise them in noticeable jumps.
**Usage:** "Late game stalls because the damage looks the same for an hour, players need to see number go up."
**Related:** idle game (incremental game, clicker), reward fanfare (victory jingle), game balance
**Plain:** The simple joy of seeing your score, money or strength get bigger and bigger.
**Simple:** Dropping coins into a clear jar and watching the pile rise is nicer than putting them in a closed box.

### reward fanfare (victory jingle)
**Meaning:** A short burst of music, animation and effects that marks a success such as winning a fight or finding a rare item. Its size should match the achievement, and frequent ones need to be brief or skippable so they don't get tiresome.
**Usage:** "The level-up jingle is great once, but after the fiftieth time it needs to be half as long."
**Related:** feedback layering, juice (game juice), chest opening sequence (reveal anticipation)
**Plain:** The little celebration with music and sparkles that the game plays when you do something well.
**Simple:** The bell that rings when someone hits the top of a strength tester at a fair.

### chest opening sequence (reveal anticipation)
**Meaning:** A staged moment that delays showing a reward, with a shaking lid, rising sound or colored glow that hints at its value. The wait builds excitement, so players who open many chests need a way to speed it up or skip it.
**Usage:** "Let a tap skip the chest animation, but keep the glow color so people still see the rarity coming."
**Related:** reward fanfare (victory jingle), feedback layering, loot box
**Plain:** The dramatic pause before a game shows what you got, used to make you curious and excited.
**Simple:** Slowly unwrapping a present while trying to guess what's inside from the shape.

### restart speed (instant retry)
**Meaning:** The time between failing and being back in control. In hard games with short attempts, restarting within a second or so by skipping death screens, reloads and repeated cutscenes keeps frustration low and makes players willing to try again.
**Usage:** "Don't reload the whole scene on death, just reset the enemies and put the player back."
**Related:** respawn (death and respawn), precision platformer, masocore and kaizo (rage game)
**Plain:** How fast you can try again after losing. The shorter the wait, the less annoying it is to fail.
**Simple:** Practicing basketball shots is easier when the ball rolls straight back to you than when you have to fetch it.

### animation blending delay (input-to-animation delay)
**Meaning:** The gap between pressing a button and seeing the character clearly start to move, often caused by slow cross-fades between animations or long wind-up poses. The game logic may react at once while the visuals lag, which players perceive as sluggish controls.
**Usage:** "Movement starts on frame one, but the 0.3 second blend out of idle makes it look like input lag."
**Related:** responsiveness (input responsiveness), animation cancelling (cancel window), animation-driven vs code-driven movement
**Plain:** You press a button and the character takes a moment to visibly do anything, because it is still smoothly changing poses.
**Simple:** A slow dimmer switch: the lamp did register your touch, but it seems late because the light creeps up.

### sense of speed
**Meaning:** The impression of moving fast, created by more than the actual velocity. A wider field of view, a low camera, nearby objects rushing past, motion blur, wind sound and slight shake all make the same speed feel faster.
**Usage:** "The car does 300 but feels slow, add roadside posts and widen the FOV as you boost."
**Related:** camera look-ahead (camera lead), screen shake (trauma-based shake), field of view
**Plain:** How fast a game feels, which depends a lot on what you see and hear and not only on the real speed.
**Simple:** Riding a bike past a fence feels much quicker than flying in a plane, where the clouds barely seem to move.

### sense of scale (size perception)
**Meaning:** How convincingly something reads as huge or tiny. Giants feel large when they move slowly, make deep delayed sounds, shake the ground, are framed by a low camera and stand next to familiar things such as doors or trees.
**Usage:** "The titan walks like a normal guy, slow the steps and add dust and rumble or it just looks close to us."
**Related:** weight (game feel), screen shake (trauma-based shake), environment art
**Plain:** The tricks that make a player feel that a creature or building is truly enormous, not just a bigger picture.
**Simple:** A photo of a large pumpkin only looks amazing once a child is standing next to it.

### idle feedback (living idle)
**Meaning:** Small ongoing movement while nothing is happening, such as breathing, blinking, swaying grass or a pulsing button. It shows that the game is still running, suggests what can be interacted with and keeps characters from looking like statues.
**Usage:** "Give the shopkeeper a breathing loop and an occasional glance, right now he looks frozen."
**Related:** procedural animation, oscillation with sine (bobbing, pulsing), juice (game juice)
**Plain:** Tiny movements in a game while you aren't doing anything, so the world still seems alive.
**Simple:** A sleeping cat still breathes and twitches an ear, which is how you know it isn't a stuffed toy.

### overjuicing (feedback overload)
**Meaning:** Adding so much shake, flash, particles and sound that the player can no longer read what is happening or which event matters. It can also cause discomfort, so strong effects are saved for big moments and often offered with intensity settings.
**Usage:** "We're overjuicing it, every coin shakes the screen and you can't see the boss's tell anymore."
**Related:** juice (game juice), readability (gameplay readability), feedback layering
**Plain:** So many flashy effects that the game gets confusing or tiring to look at.
**Simple:** If every sentence on a page is highlighted in bright yellow, you can no longer tell which one is important.

### kinesthetics (kinesthetic design)
**Meaning:** The part of game design concerned with the bodily sense of controlling something virtual: how input, motion, camera and feedback combine into a feeling in the hands. Designers tune it by playing and adjusting values, since it is hard to judge from a document.
**Usage:** "The mechanics are fine on paper, it's the kinesthetics of the grapple that need another week."
**Related:** game feel, responsiveness (input responsiveness), haptics (rumble, vibration feedback)
**Plain:** The study of how moving things in a game feels to your body, even though you are only pressing buttons or a screen.
**Simple:** Two pens can write the same words, yet one glides nicely and the other scratches. Designers care about that difference.

### game feel
**Meaning:** The moment-to-moment sensation of controlling a game, shaped by input response, movement physics, camera, animation and sound. Juice, the extra effects that make actions feel punchy, is one part of it, but feedback can't fix controls that respond badly.
**Usage:** "Get the game feel right in a gray box level before anyone starts on the art."
**Related:** juice (game juice), responsiveness (input responsiveness), kinesthetics (kinesthetic design), weight (game feel)
**Plain:** How nice it is to play a game with your hands: whether moving, jumping and hitting respond well and feel satisfying.
**Simple:** A good door handle and a wobbly one both open the door, but only one feels pleasant to use.
