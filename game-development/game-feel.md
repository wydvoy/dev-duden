### coyote time (ledge grace period)
**Meaning:** A short window after leaving a ledge in which a jump still counts as grounded. It hides the gap between what the player saw and what the physics step recorded.
**Usage:** "We added 100 ms of coyote time and the "my jump didn't register" reports stopped."
**Related:** jump buffering, ledge forgiveness, input buffering, perceived latency

### hitstop (hit pause, hit lag)
**Meaning:** A brief freeze or slowdown of attacker and target at the moment of contact, usually 50 to 150 ms, that makes an impact read as heavy.
**Usage:** "Light attacks get 3 frames of hitstop, the hammer gets 9, and now you can feel the difference."
**Related:** impact frame, screen shake, weight, animation cancelling

### impact frame
**Meaning:** A single exaggerated frame at the moment of contact, such as a flash, inverted colours or an extreme pose, that sells the force of a hit.
**Usage:** "The impact frame is one white silhouette on contact, then hitstop holds the pose."
**Related:** hitstop, squash and stretch, telegraphing, juice

### jump buffering
**Meaning:** Storing a jump press made shortly before landing and executing it on the first grounded frame.
**Usage:** "With 120 ms of jump buffering the player can chain hops without frame-perfect timing."
**Related:** coyote time, input buffering, variable jump height

### input buffering (action queueing)
**Meaning:** Remembering an input that arrives while the character cannot act yet and running it as soon as the current action allows.
**Usage:** "The dodge was dropped during recovery frames, so we buffer the last input for 150 ms."
**Related:** jump buffering, animation cancelling, input-to-photon latency

### screen shake (trauma-based shake)
**Meaning:** Short procedural camera displacement after an event. The trauma model stores one decaying value from 0 to 1 and shakes by its square or cube, so small hits stay subtle and stacked hits grow.
**Usage:** "Every explosion adds 0.4 trauma, and the shake uses trauma squared with Perlin noise."
**Related:** hitstop, camera damping, motion comfort, juice

### camera look-ahead (camera lead)
**Meaning:** Shifting the camera toward the direction of movement or aim so the player sees more of what is coming.
**Usage:** "At sprint speed the camera leads by three metres, so obstacles enter the frame earlier."
**Related:** camera damping, readability, motion comfort

### camera damping (camera smoothing)
**Meaning:** Moving the camera toward its target over time with a spring or exponential decay instead of snapping. It should be frame-rate independent.
**Usage:** "Use a critically damped spring for the follow camera, because the plain lerp changes with frame rate."
**Related:** camera look-ahead, easing curves, motion comfort

### acceleration curve
**Meaning:** The function that maps time or current speed to acceleration when input starts. It decides whether a character feels instant, floaty or heavy.
**Usage:** "The acceleration curve reaches top speed in 80 ms on foot and in 900 ms in the truck."
**Related:** deceleration curve, weight, turn rate, air control

### deceleration curve (friction curve)
**Meaning:** The function that slows a body after input stops or reverses. It is tuned separately from acceleration because stopping precision matters more than starting speed.
**Usage:** "Doubling ground friction on reversal fixed the ice-skating feel without touching top speed."
**Related:** acceleration curve, friction coefficient, momentum preservation

### air control
**Meaning:** How strongly input can change horizontal velocity while airborne, usually as a fraction of ground acceleration.
**Usage:** "Air control is 60 percent of ground control, enough to correct a jump but not to turn around."
**Related:** variable jump height, fast fall, momentum preservation

### variable jump height
**Meaning:** Making the jump higher the longer the button is held, normally by cutting upward velocity or raising gravity on release.
**Usage:** "Releasing early multiplies upward velocity by 0.5, which gives us variable jump height."
**Related:** apex hang, fast fall, jump buffering

### apex hang (gravity modulation)
**Meaning:** Lowering gravity near the top of a jump so the player gets a moment to aim the landing.
**Usage:** "Below 1 m/s of vertical speed we halve gravity, and that apex hang makes platforming readable."
**Related:** variable jump height, fast fall, air control

### fast fall
**Meaning:** Raising downward gravity or speed on the way down, always or on input, so jumps feel snappy instead of floaty.
**Usage:** "Falling uses 1.8 times gravity, and holding down triggers a stronger fast fall."
**Related:** apex hang, variable jump height, air control

### corner correction (corner nudge)
**Meaning:** Pushing a character sideways by a few pixels or centimetres when it clips a corner, so a near miss becomes a success.
**Usage:** "Corner correction shifts the player up to 4 pixels when the head bumps a ceiling edge."
**Related:** ledge forgiveness, coyote time, collision margin

### ledge forgiveness (edge forgiveness)
**Meaning:** Accepting a grab, landing or step that misses the edge by a small tolerance.
**Usage:** "The grab box is larger than the hand mesh, so ledge forgiveness covers about 15 cm."
**Related:** corner correction, coyote time, step offset

### step offset (step-up height)
**Meaning:** The maximum height a character controller climbs without a jump, so kerbs and stairs do not block movement.
**Usage:** "Step offset is 0.35 m, and the camera smooths the vertical pop."
**Related:** slope handling, character controller, camera damping

### slope handling
**Meaning:** The rules for moving on inclines: projecting velocity onto the surface, limiting the walkable angle, staying grounded downhill and sliding when it is too steep.
**Usage:** "Without ground snapping in the slope handling, the character bounced down every hill."
**Related:** step offset, character controller, contact normal

### animation cancelling (cancel window)
**Meaning:** Letting a new action interrupt the remaining frames of the current one at defined points, so control returns before the animation ends.
**Usage:** "The reload can be cancelled into a sprint until the magazine is in, then it commits."
**Related:** input buffering, hitstop, animation state graph

### procedural animation
**Meaning:** Motion computed at run time from rules, physics or inverse kinematics instead of played from authored clips.
**Usage:** "The spider has no walk cycle, its legs are procedural animation driven by foot targets."
**Related:** procedural walk cycle, foot planting, active ragdoll

### active ragdoll (physical animation)
**Meaning:** A ragdoll whose joints use motors to follow an animation pose, so the body reacts to forces and still tries to act.
**Usage:** "The active ragdoll stumbles when pushed and recovers because the motors keep chasing the run pose."
**Related:** ragdoll, procedural animation, joints

### juice (game juice)
**Meaning:** The sum of small, redundant responses to an action, such as particles, sound, shake and scale pops, that makes a simple interaction satisfying.
**Usage:** "The mechanic works with grey boxes, so now we can add juice without hiding a weak core."
**Related:** feedback layering, screen shake, hitstop, squash and stretch

### feedback layering
**Meaning:** Answering one action on several senses at once, for example animation, sound and vibration, each carrying part of the message.
**Usage:** "With feedback layering the player still knows the shot landed when the sound is off."
**Related:** juice, haptics, readability, accessibility

### haptics (rumble, vibration feedback)
**Meaning:** Touch feedback from motors or actuators, described by strength, frequency and duration and synchronised with picture and sound.
**Usage:** "Use a sharp 20 ms haptic tick for each detent and a low rumble for the engine."
**Related:** adaptive triggers, feedback layering, LFE channel

### adaptive triggers
**Meaning:** Controller triggers with software-controlled resistance, so a pull can feel stiff, notched or released at a set point.
**Usage:** "The bow uses adaptive triggers: resistance rises with draw distance and drops on release."
**Related:** haptics, feedback layering, input dead zone

### aim assist (reticle friction, aim magnetism)
**Meaning:** Help for imprecise input: slowing the cursor near a target, pulling it along with target movement or enlarging the hit area.
**Usage:** "Aim assist slows the stick by 40 percent inside the target cone but never moves the reticle on its own."
**Related:** response curve, input dead zone, turn rate

### input dead zone (stick dead zone)
**Meaning:** The range around the resting position of an analogue input that is treated as zero to hide drift and noise. The remaining range is rescaled so movement starts smoothly.
**Usage:** "We use a radial dead zone of 12 percent and rescale the rest, otherwise slow walking is impossible."
**Related:** stick response curve, aim assist, haptics

### stick response curve (input response curve)
**Meaning:** The mapping from raw analogue input to game input after the dead zone, often exponential to give precision near the centre.
**Usage:** "An exponent of 1.7 on the stick response curve makes small aim corrections easy."
**Related:** input dead zone, turn rate, aim assist

### turn rate (sensitivity curve)
**Meaning:** The speed at which view or body rotates for a given input, often with extra acceleration at full deflection.
**Usage:** "Turn rate ramps up after 200 ms at full stick, so you can spin fast and still aim."
**Related:** stick response curve, acceleration curve, motion comfort

### readability (gameplay readability)
**Meaning:** How quickly a player can tell what something is, what it is doing and what it will do next, under real play conditions.
**Usage:** "Readability dropped when we added foliage, so enemies now get a rim light."
**Related:** telegraphing, silhouette detail, visual hierarchy

### telegraphing (attack tell)
**Meaning:** Showing an upcoming action early enough for the player to react, through pose, sound, light or ground markers.
**Usage:** "The slam is telegraphed for 600 ms, which is fair at our measured reaction times."
**Related:** readability, anticipation, risk versus reward

### weight (game feel)
**Meaning:** The impression that an object has mass, created by acceleration, anticipation, follow-through, sound and camera response instead of by the physics mass value.
**Usage:** "The mech had no weight until we delayed the torso and added ground dust to each step."
**Related:** hitstop, acceleration curve, anticipation, feedback layering

### momentum preservation
**Meaning:** Keeping built-up velocity across jumps, slides, landings and state changes instead of resetting it.
**Usage:** "Momentum preservation through the slide is what makes speedrunning this level fun."
**Related:** air control, deceleration curve, mastery curve

### responsiveness (input responsiveness)
**Meaning:** How quickly and directly the game shows a reaction to input; it comes from low input latency, a visible response on the first frame and no long wind-ups on common actions.
**Usage:** "Jump feels mushy because nothing moves for 80 ms; start the squash on the first frame."
**Related:** input buffering, animation cancelling, input latency with temporal methods and frame generation, weight
